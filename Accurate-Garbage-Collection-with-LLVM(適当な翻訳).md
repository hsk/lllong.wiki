LLVMで正確なガベージコレクション(適当な翻訳)

この翻訳は、読む為に適当に訳した物です。
原文 http://llvm.org/docs/GarbageCollection.html を見る参考程度で参照してください。

- [イントロダクション](#introduction)
    - [ゴールおよび非ゴール](#goals-and-non-goals)
- [はじめに](#getting-started)
    - [コンパイラ中](#in-your-compiler)
    - [ランタイム内](#in-your-runtime)
    - [シャドースタックについて](#about-the-shadow-stack)
- [IR機能](#ir-features)
    - [GCコード生成の特殊化: gc "..."](#specifying-gc-code-generation-gc)
    - [スタック上のGCルートの識別: llvm.gcroot](#gcroot)
    - [ヒープ内のリーディングとライティング参照](#reading-and-writing-references-in-the-heap)
        - [ライトバリア: llvm.gcwrite](#write-barrier-llvm-gcwrite)
        - [リードバリア: llvm.gcread](#read-barrier-llvm-gcread)
- [GCプラグインの実装](#implementing-a-collector-plugin)
    - [利用可能な機能の概要](#overview-of-available-features)
    - [スタックマップの計算](#computing-stack-maps)
    - [ルートをnullに初期化: InitRoots](#initializing-roots-to-null-initRoots)
    - [組み込み関数のカスタム化: CustomRoots, CustomReadBarriers, CustomWriteBarriers](#custom-lowering-of-intrinsics-customroots-customreadbarriers-and-customwritebarriers)
    - [セーフポイントの生成: NeededSafePoints](#generating-safe-points-neededsafepoints)
    - [アセンブリコードの発行: GCMetadataPrinter](#emitting-assembly-code-gcmetadataprinter)
- [参考文献](#references)

## イントロダクション <a name="introduction"></a>

Garbage collection is a widely used technique that frees the programmer from having to know the lifetimes of heap objects, making software easier to produce and maintain. Many programming languages rely on garbage collection for automatic memory management. There are two primary forms of garbage collection: conservative and accurate.

ガーベジ・コレクションは、ソフトウェアを生産し維持するのにより簡単にして、山のようなオブジェクトの一生を知らなければならないことからプログラマを解放する、広く用いられている技術です。
多くのプログラミング言語が自動メモリ管理用ガーベジ・コレクションに依存しています。
ガーベジ・コレクションの2つの主要な形式があります:保守的GCと正確なGCです。


Conservative garbage collection often does not require any special support from either the language or the compiler: it can handle non-type-safe programming languages (such as C/C++) and does not require any special information from the compiler. The Boehm collector is an example of a state-of-the-art conservative collector.

保守的なガーベジ・コレクションは、とくに言語やコンパイラのいずれかからも特別な支援を要求しません:
そしてタイプ安全ではないプログラミング言語(C/C++のような)を扱うことができ、コンパイラーからの特別の情報を必要としません。
[Boehm GC](http://www.hpl.hp.com/personal/Hans_Boehm/gc/)は最先端技術の保守的なコレクターの例です。

Accurate garbage collection requires the ability to identify all pointers in the program at run-time (which requires that the source-language be type-safe in most cases). Identifying pointers at run-time requires compiler support to locate all places that hold live pointer variables at run-time, including the processor stack and registers.

正確なガーベジコレクションは、ランタイム(それはソース言語がほとんどの場合タイプ安全であることを必要とする)がプログラム中のポインタをすべて識別する事を要求します。
ランタイムでポインタを識別するということは、[処理系のスタックおよびレジスタ](#gcroot)を含むランタイム内のポインタ変数を保持する場所をすべて見つけることをコンパイラにサポートする事を要求するという事です。

Conservative garbage collection is attractive because it does not require any special compiler support, but it does have problems. In particular, because the conservative garbage collector cannot know that a particular word in the machine is a pointer, it cannot move live objects in the heap (preventing the use of compacting and generational GC algorithms) and it can occasionally suffer from memory leaks due to integer values that happen to point to objects in the program. In addition, some aggressive compiler transformations can break conservative garbage collectors (though these seem rare in practice).

特別なコンパイラの支援を必要としないので、保守的なガーベジコレクションは魅力的ですが、いくつか問題があります。
メモリ上のあるのワードがポインタであることを保守的なGCは知ることができないので、それは特にメモリ上(圧縮および世代のGCのアルゴリズムの使用を防いで)の実オブジェクトを移動させることができません。また、保守的GCでは時々偶然プログラム中のオブジェクトを指す整数値によりメモリリークする場合があります。
さらに、いくつかのアグレッシブなコンパイラでは保守的なGC(これらは実際まれではあるけど)を破壊してしまいます。

Accurate garbage collectors do not suffer from any of these problems, but they can suffer from degraded scalar optimization of the program. In particular, because the runtime must be able to identify and update all pointers active in the program, some optimizations are less effective. In practice, however, the locality and performance benefits of using aggressive garbage collection techniques dominates any low-level losses.

正確なGCは、これらの問題に悩まされることはありませんが、プログラムのスカラ最適化で悩まされる事があります。ランタイムは、プログラム内のアクティブなすべてのポインタを識別し、更新することができなければならないので、いくつかの最適化はあまり効果的ではありません。しかし、実際には、積極的なGC技術を用いた局所性およびパフォーマンスの利点は、任意の低レベルの欠点を上回ります。

This document describes the mechanisms and interfaces provided by LLVM to support accurate garbage collection.

このドキュメントでは、正確なGCをサポートするために、LLVMによって提供されるメカニズムとインタフェースを記述します。

## ゴールおよび非ゴール <a name="goals-and-non-goals"></a>

LLVM’s intermediate representation provides garbage collection intrinsics that offer support for a broad class of collector models. For instance, the intrinsics permit:

LLVMの中間表現は、コレクタモデルの広範なクラスのサポートを提供し、ガベージコレクションの組み込み関数が用意されています。例えば、以下の組み込み関数が可能です：

- semi-space collectors
- mark-sweep collectors
- generational collectors
- reference counting
- incremental collectors
- concurrent collectors
- cooperative collectors

- セミスペースコレクタ
- マークスイープコレクタ
- 世代別コレクタ
- 参照カウント
- インクリメンタルコレクタ
- コンカレント(同時)コレクタ
- コーアペラティブ(協力的)コレクタ

We hope that the primitive support built into the LLVM IR is sufficient to support a broad class of garbage collected languages including Scheme, ML, Java, C#, Perl, Python, Lua, Ruby, other scripting languages, and more.

我々はLLVM IRに組み込まれたプリミティブサポートが Scheme、ML、Java、C＃、Perl、Python、Lua、ルビーや、その他のスクリプト言語、および多くのGC言語の広範なクラスをサポートするのに十分であることを願っています。

However, LLVM does not itself provide a garbage collector — this should be part of your language’s runtime library. LLVM provides a framework for compile time code generation plugins. The role of these plugins is to generate code and data structures which conforms to the binary interface specified by the runtime library. This is similar to the relationship between LLVM and DWARF debugging info, for example. The difference primarily lies in the lack of an established standard in the domain of garbage collection — thus the plugins.

しかし、LLVM自体はGCを提供していません。 - GCはあなたの言語のランタイムライブラリの一部である必要があります。 LLVMは、コンパイル時のコード生成プラグインのフレームワークを提供します。これらのプラグインの役割は、ランタイムライブラリによって指定されたバイナリインタフェースに適合するコードおよびデータ構造を生成することです。これは、例えば、LLVMとDWARFデバッグ情報との関係に似ています。こうしたプラグインの違いは、主に、GCのドメインで確立された標準の欠如にあります。

The aspects of the binary interface with which LLVM’s GC support is concerned are:

LLVMのGCのサポートが関係するバイナリインタフェースの特徴は、以下のとおりです:

- Creation of GC-safe points within code where collection is allowed to execute safely.
- Computation of the stack map. For each safe point in the code, object references within the stack frame must be identified so that the collector may traverse and perhaps update them.
- Write barriers when storing object references to the heap. These are commonly used to optimize incremental scans in generational collectors.
- Emission of read barriers when loading object references. These are useful for interoperating with concurrent collectors.

- コレクションを安全に実行することが許可されているコード内のGC-セーフポイントの作成。
- スタックマップの計算。コード内の各安全なポイントについては、スタックフレーム内のオブジェクトの参照は、コレクタが横断し、おそらくそれらを更新することができるように識別される必要があります。
- ヒープへのオブジェクト参照を格納する際の障壁を書く。これらは一般に、世代コレクタに増分スキャンを最適化するために使用される。
- オブジェクト参照をロードする際の障壁を読み取るの発光。これらは同時コレクターと相互運用する場合に便利です。

There are additional areas that LLVM does not directly address:

LLVMが直接扱っていない追加の領域があります。

- Registration of global roots with the runtime.
- Registration of stack map entries with the runtime.
- The functions used by the program to allocate memory, trigger a collection, etc.

- ランタイムを持つグローバルルートの登録。
- ランタイムとスタックマップエントリの登録。
- メモリを割り当てや、コレクションのトリガ、などのプログラムで使用される関数群

Computation or compilation of type maps, or registration of them with the runtime. These are used to crawl the heap for object references.
In general, LLVM’s support for GC does not include features which can be adequately addressed with other features of the IR and does not specify a particular binary interface. On the plus side, this means that you should be able to integrate LLVM with an existing runtime. On the other hand, it leaves a lot of work for the developer of a novel language. However, it’s easy to get started quickly and scale up to a more sophisticated implementation as your compiler matures.

計算やランタイムと型マップ、またはそれらの登録のコンパイル。これらはオブジェクト参照のヒープをクロールするために使用されます。
一般的には、GCのためにLLVMのサポートは十分にIRの他の機能で対処することができ、特定のバイナリインタフェースが指定されていない機能が含まれていません。プラス側では、これを使用すると、既存のランタイムとLLVMを統合することができる必要があることを意味します。一方、新規な言語の開発者が多くの作業を残す。しかし、それはすぐに開始され、あなたのコンパイラが成熟するにつれて、より洗練された実装にスケールアップするために簡単です。

## はじめに <a name="getting-started"></a>

Using a GC with LLVM implies many things, for example:

LLVMでGCを使用すると、多くのことを意味します、たとえば：

- Write a runtime library or find an existing one which implements a GC heap.
    1. Implement a memory allocator.
    2. Design a binary interface for the stack map, used to identify references within a stack frame on the machine stack.*
    3. Implement a stack crawler to discover functions on the call stack.*
    4. Implement a registry for global roots.
    5. Design a binary interface for type maps, used to identify references within heap objects.
    6. Implement a collection routine bringing together all of the above.
- ランタイムライブラリを書くまたはGCヒープを実装し、既存のものを見つける.
    1.  メモリアロケータを実装します
    2.  マシンのスタック上のスタックフレーム内の参照を識別するために使用されるスタックマップのバイナリインタフェースを設計*
    3. コールスタック上で関数を検出するためのスタッククローラーを実装*
    4. グローバルルートのレジストリを実装します。
    5. ヒープオブジェクト内の参照を識別するために使用されるタイプのマップ、のバイナリインタフェースを設計します。
    6. 上記のすべてを纏めたコレクションルーチンを実装します。
- Emit compatible code from your compiler.
    - Initialization in the main function.
    - Use the gc "..." attribute to enable GC code generation (or F.setGC("...")).
    - Use @llvm.gcroot to mark stack roots.
    - Use @llvm.gcread and/or @llvm.gcwrite to manipulate GC references, if necessary.
    - Allocate memory using the GC allocation routine provided by the runtime library.
    - Generate type maps according to your runtime’s binary interface.
- コンパイラから互換性のあるコードを発行する
    -  メイン関数で初期化
    -  GCを有効にする属性"..."を使用してGCのコード生成（または F.setGC("..."))
    -  @llvm.gcrootを使いスタックルートをマークします
    - 必要に応じてGCの参照を操作する@llvm.gcreadまたは/および@llvm.gcwriteを使う
    - ランタイムライブラリが提供するGC割り当てルーチンを使用してメモリを割り当てます
    - あなたのランタイムのバイナリインタフェースに従って型マップを生成します
- Write a compiler plugin to interface LLVM with the runtime library.*
    - Lower @llvm.gcread and @llvm.gcwrite to appropriate code sequences.*
    - Compile LLVM’s stack map to the binary form expected by the runtime.
    - Load the plugin into the compiler. Use llc -load or link the plugin statically with your language’s compiler.*
    - Link program executables with the runtime.
- ランタイムライブラリとのLLVMのインターフェイスとなるコンパイラプラグインを書く*
    -  @llvm.gcread と @llvm.gcwrite を適切なコードシーケンスへ落とす*
    -  ランタイムが期待するバイナリ形式にLLVMのスタックマップをコンパイルします
    -  コンパイラにプラグインをロードします。llc -loadを使うか、またはあなたの言語のコンパイラで静的にプラグインをリンクします*
    -  プログラムの実行可能ファイルとランタイムをリンクします

To help with several of these tasks (those indicated with a *), LLVM includes a highly portable, built-in ShadowStack code generator. It is compiled into llc and works even with the interpreter and C backends.

これらのタスク（それらは*で示された）のいくつかを支援するために、LLVMは、移植性の高い、組み込みシャドウスタックコードジェネレータが含まれています。これは、llcでコンパイルされ、インタプリタとCのバックエンドでも動作します。

## In your compiler  <a name="in-your-compiler"></a>

コンパイラ内の呼び出し

To turn the shadow stack on for your functions, first call:

あなたの関数のためにシャドウスタックをオンにするには、最初に:

```
F.setGC("shadow-stack");
```

for each function your compiler emits. Since the shadow stack is built into LLVM, you do not need to load a plugin.

を関数ごとにコンパイラ発行者が呼び出します。シャドウスタックはLLVMに組み込まれているので、プラグインをロードする必要はありません。

Your compiler must also use @llvm.gcroot as documented. Don’t forget to create a root for each intermediate value that is generated when evaluating an expression. In h(f(), g()), the result of f() could easily be collected if evaluating g() triggers a collection.

ドキュメント化されているように、コンパイラも @llvm.gcroot を使わなければなりません。式を評価するときに生成され、それぞれの中間値のルートを作成することを忘れないでください。

g() の評価時のコレクションをトリガーする場合、h(f(), g())では、f()の結果を簡単に収集することができます。

There’s no need to use @llvm.gcread and @llvm.gcwrite over plain load and store for now. You will need them when switching to a more advanced GC.

現在のところプレーンなloadとstore経由で @llvm.gcwrite と @llvm.gcread を使用する必要はありません。より高度なGCに切り替えるときには、必要になります。

## In your runtime  <a name="in-your-runtime"></a>

ランタイム内の呼び出し

The shadow stack doesn’t imply a memory allocation algorithm. A semispace collector or building atop malloc are great places to start, and can be implemented with very little code.

シャドウスタックは、メモリ割り当てアルゴリズムを意味するものではありません。 セミスペースコレクタまたはmallocの始めのビルドは開始するのに最適な場所で、とても小さいコードで実装できます。

When it comes time to collect, however, your runtime needs to traverse the stack roots, and for this it needs to integrate with the shadow stack. Luckily, doing so is very simple. (This code is heavily commented to help you understand the data structure, but there are only 20 lines of meaningful code.)

GCをする時ときは、しかし、あなたのランタイムはスタックルートを横断する必要があり、このために、それはシャドースタックと統合する必要があります。幸いにも、そうすることは非常に簡単です。 （このコードは重くて、データ構造を理解するためにコメントしましたが、意味のあるコードの行数は20行だけです。）

```
/// @brief The map for a single function's stack frame.  One of these is
///        compiled as constant data into the executable for each function.
///
/// Storage of metadata values is elided if the %metadata parameter to
/// @llvm.gcroot is null.
struct FrameMap {
  int32_t NumRoots;    //< Number of roots in stack frame.
  int32_t NumMeta;     //< Number of metadata entries.  May be < NumRoots.
  const void *Meta[0]; //< Metadata for each root.
};

/// @brief A link in the dynamic shadow stack.  One of these is embedded in
///        the stack frame of each function on the call stack.
struct StackEntry {
  StackEntry *Next;    //< Link to next stack entry (the caller's).
  const FrameMap *Map; //< Pointer to constant FrameMap.
  void *Roots[0];      //< Stack roots (in-place array).
};

/// @brief The head of the singly-linked list of StackEntries.  Functions push
///        and pop onto this in their prologue and epilogue.
///
/// Since there is only a global list, this technique is not threadsafe.
StackEntry *llvm_gc_root_chain;

/// @brief Calls Visitor(root, meta) for each GC root on the stack.
///        root and meta are exactly the values passed to
///        @llvm.gcroot.
///
/// Visitor could be a function to recursively mark live objects.  Or it
/// might copy them to another heap or generation.
///
/// @param Visitor A function to invoke for every GC root on the stack.
void visitGCRoots(void (*Visitor)(void **Root, const void *Meta)) {
  for (StackEntry *R = llvm_gc_root_chain; R; R = R->Next) {
    unsigned i = 0;

    // For roots [0, NumMeta), the metadata pointer is in the FrameMap.
    for (unsigned e = R->Map->NumMeta; i != e; ++i)
      Visitor(&R->Roots[i], R->Map->Meta[i]);

    // For roots [NumMeta, NumRoots), the metadata pointer is null.
    for (unsigned e = R->Map->NumRoots; i != e; ++i)
      Visitor(&R->Roots[i], NULL);
  }
}
```

## シャドースタックについて <a name="about-the-shadow-stack"></a>

Unlike many GC algorithms which rely on a cooperative code generator to compile stack maps, this algorithm carefully maintains a linked list of stack roots [Henderson2002]. This so-called “shadow stack” mirrors the machine stack. Maintaining this data structure is slower than using a stack map compiled into the executable as constant data, but has a significant portability advantage because it requires no special support from the target code generator, and does not require tricky platform-specific code to crawl the machine stack.

スタックマップをコンパイルするための協調コードジェネレーターに頼る多くのGCアルゴリズムとは異なり、このアルゴリズムでは、慎重にスタック根のリンクリストを保持[Henderson2002]。このいわゆる"影のスタックは"マシンスタックを反映しています。このデータ構造を維持することは、定数データとして実行ファイルにコンパイルスタックマップを使用するよりも遅くなりますが、それはターゲット·コード·ジェネレータからの特別な支援を必要としないため、大幅な移植性の優位性を持っており、マシンをクロールするトリッキーなプラットフォーム固有のコードを必要としませんスタック。

The tradeoff for this simplicity and portability is:

このシンプルさと可搬性のためのトレードオフは、次のとおりです:

High overhead per function call.
Not thread-safe.
Still, it’s an easy way to get started. After your compiler and runtime are up and running, writing a plugin will allow you to take advantage of more advanced GC features of LLVM in order to improve performance.


関数呼び出しごとの高いオーバーヘッド。
スレッド·セーフではない。
それでも、始めるための簡単な方法です。あなたのコンパイラとランタイムが起動して、プラグインを書いて、実行すると、パフォーマンスを向上させるために、あなたはLLVMのより高度なGCの機能を利用することができます後。

## IR 機能 <a name="ir-features"></a>

This section describes the garbage collection facilities provided by the LLVM intermediate representation. The exact behavior of these IR features is specified by the binary interface implemented by a code generation plugin, not by this document.

このセクションでは、LLVM中間表現が提供するガベージコレクションの機能について説明します。これらのIR機能の正確な動作はしない、この文書によって、コード生成プラグインによって実装バイナリインターフェイスによって指定されます。

These facilities are limited to those strictly necessary; they are not intended to be a complete interface to any garbage collector. A program will need to interface with the GC library using the facilities provided by that program.

これらの機能は、厳密に必要なものに限られ、それらは任意のガーベジコレクタに完全なインタフェースであることを意図するものではない。プログラムは、そのプログラムが提供する機能を使用してGCライブラリとのインターフェイスにする必要があります。

## Specifying GC code generation: gc "..."  <a name="specifying-gc-code-generation-gc"></a>

```
define ty @name(...) gc "name" { ...
```

The gc function attribute is used to specify the desired GC style to the compiler. Its programmatic equivalent is the setGC method of Function.

GC関数属性はコンパイラに所望のGCスタイルを指定するために使用される。そのプログラム的同等機能のsetGCメソッドです。

Setting gc "name" on a function triggers a search for a matching code generation plugin “name”; it is that plugin which defines the exact nature of the code generated to support GC. If none is found, the compiler will raise an error.

機能にGCの"名"を設定すると、一致するコード生成プラグイン"名"を検索をトリガし、それはGCをサポートするために、生成されたコードの正確な性質を定義するプラグインです。見つからなかった場合、コンパイラはエラーを発生させます。

Specifying the GC style on a per-function basis allows LLVM to link together programs that use different garbage collection algorithms (or none at all).

関数単位でGCのスタイルを指定すると、LLVMが別ガベージコレクションアルゴリズム（またはまったくなし）を使用したプログラムを一緒にリンクすることができます。

## Identifying GC roots on the stack: llvm.gcroot <a name="gcroot"></a>

```
void @llvm.gcroot(i8** %ptrloc, i8* %metadata)
```

The llvm.gcroot intrinsic is used to inform LLVM that a stack variable references an object on the heap and is to be tracked for garbage collection. The exact impact on generated code is specified by a compiler plugin. All calls to llvm.gcroot must reside inside the first basic block.

llvm.gcroot組み込み関数はスタック変数参照ヒープ上のオブジェクトとでは、ガベージコレクションのために追跡することがLLVMに通知するために使用されます。生成されたコード上の具体的な影響は、コンパイラプラグインで指定されます。 llvm.gcrootへのすべての呼び出しは、最初に基本的なブロック内に存在する必要があります。

A compiler which uses mem2reg to raise imperative code using alloca into SSA form need only add a call to @llvm.gcroot for those variables which a pointers into the GC heap.

これらの変数のために@llvm.gcrootの呼び出しを追加だけSSA形式にallocaをを必要とする使用が不可欠コードを高めるためmem2reg使用コンパイラGCヒープにどのポインタ。

It is also important to mark intermediate values with llvm.gcroot. For example, consider h(f(), g()). Beware leaking the result of f() in the case that g() triggers a collection. Note, that stack variables must be initialized and marked with llvm.gcroot in function’s prologue.

The first argument must be a value referring to an alloca instruction or a bitcast of an alloca. The second contains a pointer to metadata that should be associated with the pointer, and must be a constant or global value address. If your target collector uses tags, use a null pointer for metadata.

The %metadata argument can be used to avoid requiring heap objects to have ‘isa’ pointers or tag bits. [Appel89, Goldberg91, Tolmach94] If specified, its value will be tracked along with the location of the pointer in the stack frame.

Consider the following fragment of Java code:

それはllvm.gcrootと中間値をマークすることも重要です。例えば、（、F（）G（））をHを考える。 gは（）コレクションをトリガした場合には、F（）の結果を漏れ用心。注意、スタック変数が初期化され、関数のプロローグでllvm.gcrootでマークされなければならないこと。

最初の引数は、allocaを命令またはallocaをのbitcastを参照値でなければなりません。第二には、ポインタに関連付けられている必要があり、メタデータへのポインタが含まれており、定数またはグローバル値アドレスである必要があります。ターゲットコレクタはタグを使用している場合、メタデータにNULLポインタを使用しています。

％のメタデータ引数は、ヒープ·オブジェクト'は、ISA'ポインタまたはタグビットを有することが必要を避けるために使用することができる。 [Appel89、Goldberg91、Tolmach94]指定した場合、その値はスタックフレーム内のポインタの位置と一緒に追跡されます。

Javaコードの次のフラグメントを考えてみます。

```
{
  Object X;   // A null-initialized reference to an object
  ...
}
```

This block (which may be located in the middle of a function or in a loop nest), could be compiled to this LLVM code:

このブロックは（関数の途中で又はループネスト内に配置することができる）、このLLVMコードにコンパイルすることができる。

```
Entry:
   ;; In the entry block for the function, allocate the
   ;; stack space for X, which is an LLVM pointer.
   %X = alloca %Object*

   ;; Tell LLVM that the stack space is a stack root.
   ;; Java has type-tags on objects, so we pass null as metadata.
   %tmp = bitcast %Object** %X to i8**
   call void @llvm.gcroot(i8** %tmp, i8* null)
   ...

   ;; "CodeBlock" is the block corresponding to the start
   ;;  of the scope above.
CodeBlock:
   ;; Java null-initializes pointers.
   store %Object* null, %Object** %X

   ...

   ;; As the pointer goes out of scope, store a null value into
   ;; it, to indicate that the value is no longer live.
   store %Object* null, %Object** %X
   ...
```

## Reading and writing references in the heap <a name="reading-and-writing-references-in-the-heap"></a>

Some collectors need to be informed when the mutator (the program that needs garbage collection) either reads a pointer from or writes a pointer to a field of a heap object. The code fragments inserted at these points are called read barriers and write barriers, respectively. The amount of code that needs to be executed is usually quite small and not on the critical path of any computation, so the overall performance impact of the barrier is tolerable.

Barriers often require access to the object pointer rather than the derived pointer (which is a pointer to the field within the object). Accordingly, these intrinsics take both pointers as separate arguments for completeness. In this snippet, %object is the object pointer, and %derived is the derived pointer:

ミューテータ（ガベージコレクションが必要なプログラム）のいずれかからポインタを読み取るか、ヒープオブジェクトのフィールドへのポインタを書き込むときに、一部のコレクターは、通知する必要があります。これらのポイントで挿入されたコード断片はバリアを読んで、それぞれの障壁を書くと呼ばれています。実行する必要があるコードの量は、通常、任意の計算のクリティカルパス上にかなり小さくないので、バリアの全体的なパフォーマンスの影響は許容できます。

障壁はしばしばむしろ派生ポインタ（オブジェクト内のフィールドへのポインタである）よりもオブジェクトポインタへのアクセスを必要とする。したがって、これらの組み込み関数は完全に別々の引数として両方のポインタを取る。このスニペットでは、％のオブジェクトは、オブジェクトのポインタで、派生％が派生ポインタです。

```
;; An array type.
%class.Array = type { %class.Object, i32, [0 x %class.Object*] }
...

;; Load the object pointer from a gcroot.
%object = load %class.Array** %object_addr

;; Compute the derived pointer.
%derived = getelementptr %object, i32 0, i32 2, i32 %n
```

LLVM does not enforce this relationship between the object and derived pointer (although a plugin might). However, it would be an unusual collector that violated it.

The use of these intrinsics is naturally optional if the target GC does require the corresponding barrier. Such a GC plugin will replace the intrinsic calls with the corresponding load or store instruction if they are used.

LLVMは、オブジェクトと派生ポインタ（プラグインかもしれないが）の間にこの関係を強制しません。しかし、それに違反珍しいコレクタであろう。

ターゲットGCが対応するバリアを必要ない場合、これらの組み込み関数の使用は当然オプションです。それらが使用されている場合、このようなGCプラグインが対応するロードまたはストア命令との本質的な呼び出しに置き換えられます。

## Write barrier: llvm.gcwrite <a name="write-barrier-llvm-gcwrite"></a>

```
void @llvm.gcwrite(i8* %value, i8* %object, i8** %derived)
```

For write barriers, LLVM provides the llvm.gcwrite intrinsic function. It has exactly the same semantics as a non-volatile store to the derived pointer (the third argument). The exact code generated is specified by a compiler plugin.

Many important algorithms require write barriers, including generational and concurrent collectors. Additionally, write barriers could be used to implement reference counting.

書き込みバリアについては、LLVMはllvm.gcwrite組み込み関数が用意されています。それはまさに派生ポインタ（第三引数）には、不揮発性ストアと同じ意味を持つ。生成された正確なコードは、コンパイラプラグインで指定されます。

多くの重要なアルゴリズムは、世代と同時コレクターを含むライト障壁を、必要とする。また、書き込み障壁が参照カウントを実装するために使用することができる。

## Read barrier: llvm.gcread <a name="read-barrier-llvm-gcread"></a>

```
i8* @llvm.gcread(i8* %object, i8** %derived)
```

For read barriers, LLVM provides the llvm.gcread intrinsic function. It has exactly the same semantics as a non-volatile load from the derived pointer (the second argument). The exact code generated is specified by a compiler plugin.

Read barriers are needed by fewer algorithms than write barriers, and may have a greater performance impact since pointer reads are more frequent than writes.

読んバリアについては、LLVMはllvm.gcread組み込み関数が用意されています。それはまさに派生ポインタ（第二引数）からの非揮発性負荷と同じ意味を持っています。生成された正確なコードは、コンパイラプラグインで指定されます。

読む障壁は書き込みバリアより少ないアルゴリズムによって必要とされ、ポインタ読み取り書き込みよりも頻繁にあるため、より高いパフォーマンスの影響を与える可能性があります。

# GCプラグインの実装 <a name="implementing-a-collector-plugin"></a>

User code specifies which GC code generation to use with the gc function attribute or, equivalently, with the setGC method of Function.

To implement a GC plugin, it is necessary to subclass llvm::GCStrategy, which can be accomplished in a few lines of boilerplate code. LLVM’s infrastructure provides access to several important algorithms. For an uncontroversial collector, all that remains may be to compile LLVM’s computed stack map to assembly code (using the binary representation expected by the runtime library). This can be accomplished in about 100 lines of code.

This is not the appropriate place to implement a garbage collected heap or a garbage collector itself. That code should exist in the language’s runtime library. The compiler plugin is responsible for generating code which conforms to the binary interface defined by library, most essentially the stack map.

To subclass llvm::GCStrategy and register it with the compiler:

ユーザコードはどのGCのコード生成機能のsetGC方法で、同等に、GC関数属性で使用するか、を指定します。

GCプラグインを実装するには、それが定型数行のコードで実現できサブクラスLLVM:: GCStrategy、する必要がある。 LLVMのインフラは、いくつかの重要なアルゴリズムへのアクセスを提供します。異論コレクターのために、すべてのことに変わりは、アセンブリコードにLLVMの計算スタックマップ（ランタイムライブラリによって期待されるバイナリ表現を使用して）コンパイルすることがあります。これはコードの約100行で達成することができる。

これは、ガベージコレクトヒープまたはガベージコレクタ自体を実装するための適切な場所ではありません。そのコードは、言語のランタイムライブラリに存在する必要があります。コンパイラプラグインは最も本質ライブラリで定義されているバイナリインターフェイス、スタックマップに準拠したコードを生成するための責任があります。

サブクラスでは、コンパイラでそれをLLVM:: GCStrategyとを登録するには、次のように

```
// lib/MyGC/MyGC.cpp - Example LLVM GC plugin

#include "llvm/CodeGen/GCStrategy.h"
#include "llvm/CodeGen/GCMetadata.h"
#include "llvm/Support/Compiler.h"

using namespace llvm;

namespace {
  class LLVM_LIBRARY_VISIBILITY MyGC : public GCStrategy {
  public:
    MyGC() {}
  };

  GCRegistry::Add<MyGC>
  X("mygc", "My bespoke garbage collector.");
}
```

This boilerplate collector does nothing. More specifically:

llvm.gcread calls are replaced with the corresponding load instruction.
llvm.gcwrite calls are replaced with the corresponding store instruction.
No safe points are added to the code.
The stack map is not compiled into the executable.
Using the LLVM makefiles (like the sample project), this code can be compiled as a plugin using a simple makefile:

この定型コレクタは何もしません。具体的には：

llvm.gcreadコールは対応するロード命令に置き換えられます。
llvm.gcwriteコールは対応するストア命令に置き換えられます。
いいえセーフポイントは、コードに追加されません。
スタックマップは実行可能ファイルにコンパイルされません。
LLVMのmakefile（サンプルプロジェクトのような）を使用して、このコードは単純なmakefileを使用してプラグインとしてコンパイルすることができます：

```
# lib/MyGC/Makefile

LEVEL := ../..
LIBRARYNAME = MyGC
LOADABLE_MODULE = 1

include $(LEVEL)/Makefile.common
```

Once the plugin is compiled, code using it may be compiled using llc -load=MyGC.so (though MyGC.so may have some other platform-specific extension):

プラグインがコンパイルされると、それを使用してコードをLLC-負荷を= MyGC.soを（MyGC.soが他のプラットフォーム固有の拡張子を持っているかもしれませんが）を使用してコンパイルすることがあります。
```
$ cat sample.ll
define void @f() gc "mygc" {
entry:
        ret void
}
$ llvm-as < sample.ll | llc -load=MyGC.so
```

It is also possible to statically link the collector plugin into tools, such as a language-specific compiler front-end.

これは、静的な言語固有のコンパイラのフロントエンドなどのツール、にコレクタプラグインをリンクすることも可能です。

## 利用可能な機能の概要 <a name="overview-of-available-features"></a>

GCStrategy provides a range of features through which a plugin may do useful work. Some of these are callbacks, some are algorithms that can be enabled, disabled, or customized. This matrix summarizes the supported (and planned) features and correlates them with the collection techniques which typically require them.

GCStrategyはプラグインが有用な作業を行うことができますそれを通して機能の範囲を提供します。これらのいくつかは、コールバックされ、いくつかは、有効、無効、またはカスタマイズすることができるアルゴリズムです。この行列は、サポートされている（と予定）の機能をまとめたものと一般的に、それらを必要とするコレクションのテクニックとそれらを相関させる。


Algorithm	Done	Shadow stack	refcount	mark- sweep	copying	incremental	threaded	concurrent
stack map	✔	 	 	✘	✘	✘	✘	✘
initialize roots	✔	✘	✘	✘	✘	✘	✘	✘
derived pointers	NO	 	 	 	 	 	N*	N*
custom lowering	✔	 	 	 	 	 	 	 
gcroot	✔	✘	✘	 	 	 	 	 
gcwrite	✔	 	✘	 	 	✘	 	✘
gcread	✔	 	 	 	 	 	 	✘
safe points	 	 	 	 	 	 	 	 
in calls	✔	 	 	✘	✘	✘	✘	✘
before calls	✔	 	 	 	 	 	✘	✘
for loops	NO	 	 	 	 	 	N	N
before escape	✔	 	 	 	 	 	✘	✘
emit code at safe points	NO	 	 	 	 	 	N	N
output	 	 	 	 	 	 	 	 
assembly	✔	 	 	✘	✘	✘	✘	✘
JIT	NO	 	 	?	?	?	?	?
obj	NO	 	 	?	?	?	?	?
live analysis	NO	 	 	?	?	?	?	?
register map	NO	 	 	?	?	?	?	?

- * Derived pointers only pose a hasard to copying collections.
- ? denotes a feature which could be utilized if available.
- To be clear, the collection techniques above are defined as:

- Shadow Stack
    - The mutator carefully maintains a linked list of stack roots.
- Reference Counting
    - The mutator maintains a reference count for each object and frees an object when its count falls to zero.
- Mark-Sweep
    - When the heap is exhausted, the collector marks reachable objects starting from the roots, then deallocates unreachable objects in a sweep phase.
- Copying
    - As reachability analysis proceeds, the collector copies objects from one heap area to another, compacting them in the process. Copying collectors enable highly efficient “bump pointer” allocation and can improve locality of reference.
- Incremental
    - (Including generational collectors.) Incremental collectors generally have all the properties of a copying collector (regardless of whether the mature heap is compacting), but bring the added complexity of requiring write barriers.
- Threaded
    - Denotes a multithreaded mutator; the collector must still stop the mutator (“stop the world”) before beginning reachability analysis. Stopping a multithreaded mutator is a complicated problem. It generally requires highly platform specific code in the runtime, and the production of carefully designed machine code at safe points.
- Concurrent
    - In this technique, the mutator and the collector run concurrently, with the goal of eliminating pause times. In a cooperative collector, the mutator further aids with collection should a pause occur, allowing collection to take advantage of multiprocessor hosts. The “stop the world” problem of threaded collectors is generally still present to a limited extent. Sophisticated marking algorithms are necessary. Read barriers may be necessary.
    - As the matrix indicates, LLVM’s garbage collection infrastructure is already suitable for a wide variety of collectors, but does not currently extend to multithreaded programs. This will be added in the future as there is interest.

- *派生ポインタのみコピーコレクションにhasardをもたらす。
- ？可能であれば利用することができる機能である。
- 明確にするために、上記の回収技術は、次のように定義されています：

- シャドースタック
     - ミューテータは慎重スタック根のリンクリストを保持しています。
- 参照カウント
     - ミューテータは、各オブジェクトの参照カウントを保持し、そのカウントがゼロに低下したときにオブジェクトを解放する。
- マーク·スイープ
     - ヒープが使い果たされると、コレクタは、スイープフェーズで到達不能オブジェクトの割り当てを解除した後、根から始まる到達可能なオブジェクトをマークします。
- コピー
     - 到達可能性解析が進むと、コレクタは、プロセスでそれらを圧縮し、1ヒープ領域から別のオブジェクトにコピーします。コピーコレクターは非常に効率的 "バンプポインタ"割り当てを有効にして、参照の局所性を向上させることができます。
- インクリメンタル
     - （。世代コレクターを含む）インクリメンタルコレクターは、一般的にコピー·コレクター（関係なく、成熟したヒープは圧縮されているかどうか）のすべてのプロパティを持っていますが、書き込みバリアを必要とする複雑さをもたらす。
- スレッド
     - マルチスレッドのミューテーターを示し、コレクターはまだ到達可能性解析を開始する前に、（ "​​世界を止める"）ミューテーターを停止する必要があります。マルチスレッドのミューテーターを停止すると、複雑な問題である。それは一般的に非常にプラットフォーム固有の実行時のコード、およびセーフポイントに慎重に設計されたマシンコードの生成を必要とします。
- 同時
     - この技術では、ミューテータとコレクタは休止時間をなくすことを目標に、並行して実行する。協力的なコレクターで、コレクションとミューテータさらなるエイズはポーズコレクションがマルチプロセッサホストを活用することができ、発生する必要があります。スレッドコレクターの "世界を止める"の問題は、まだ一般的には限られた範囲内に存在している。洗練されたマーキングアルゴリズムが必要である。障壁が必要になる場合がありますお読みください。
     - 行列が示すように、LLVMのガベージコレクションのインフラはすでにコレクターの多種多様に適していますが、現在はマルチスレッドプログラムには適用されません。関心があるため、これは今後追加される。

## Computing stack maps <a name="computing-stack-maps"></a>

LLVM automatically computes a stack map. One of the most important features of a GCStrategy is to compile this information into the executable in the binary representation expected by the runtime library.

The stack map consists of the location and identity of each GC root in the each function in the module. For each root:

RootNum: The index of the root.
StackOffset: The offset of the object relative to the frame pointer.
RootMetadata: The value passed as the %metadata parameter to the @llvm.gcroot intrinsic.
Also, for the function as a whole:

getFrameSize(): The overall size of the function’s initial stack frame,
not accounting for any dynamic allocation.

roots_size(): The count of roots in the function.

To access the stack map, use GCFunctionMetadata::roots_begin() and -end() from the GCMetadataPrinter:


LLVMは、自動的にスタックマップを計算します。 GCStrategyの最も重要な特徴の一つは、ランタイムライブラリによって期待されるバイナリ表現で実行可能ファイルにこの情報を収集することである。

スタックマップは、モジュール内の各関数の各GCルートの場所とアイデンティティで構成されています。各ルートの場合：

RootNum：ルートのインデックス。
StackOffset：フレームポインタに対して相対的にオブジェクトのオフセット。
RootMetadata：内因をthe@llvm.gcrootする％メタパラメータとして渡された値。
また、全体としての機能のために：

（）getFrameSize：関数の初期スタックフレーム全体のサイズ、
任意の動的割り当てを占めていない。

（）roots_size：関数内の根のカウント。

スタックマップにアクセスするには、GCMetadataPrinterからGCFunctionMetadata:: roots_begin（）とエンド（）を使用します。

```
for (iterator I = begin(), E = end(); I != E; ++I) {
  GCFunctionInfo *FI = *I;
  unsigned FrameSize = FI->getFrameSize();
  size_t RootCount = FI->roots_size();

  for (GCFunctionInfo::roots_iterator RI = FI->roots_begin(),
                                      RE = FI->roots_end();
                                      RI != RE; ++RI) {
    int RootNum = RI->Num;
    int RootStackOffset = RI->StackOffset;
    Constant *RootMetadata = RI->Metadata;
  }
}
```

If the llvm.gcroot intrinsic is eliminated before code generation by a custom lowering pass, LLVM will compute an empty stack map. This may be useful for collector plugins which implement reference counting or a shadow stack.

llvm.gcroot組み込み関数はカスタム降下パスでコード生成の前に解消されている場合は、LLVMは空のスタックマップを計算します。これは、参照カウントまたはシャドウスタックを実装するコレクタプラグインの役に立つかもしれません。

## Initializing roots to null: InitRoots <a name="initializing-roots-to-null-nitRoots"></a>

```
MyGC::MyGC() {
  InitRoots = true;
}
```

When set, LLVM will automatically initialize each root to null upon entry to the function. This prevents the GC’s sweep phase from visiting uninitialized pointers, which will almost certainly cause it to crash. This initialization occurs before custom lowering, so the two may be used together.

Since LLVM does not yet compute liveness information, there is no means of distinguishing an uninitialized stack root from an initialized one. Therefore, this feature should be used by all GC plugins. It is enabled by default.

## Custom lowering of intrinsics: CustomRoots, CustomReadBarriers, and CustomWriteBarriers <a name="custom-lowering-of-intrinsics-customroots-customreadbarriers-and-customwritebarriers"></a>

For GCs which use barriers or unusual treatment of stack roots, these flags allow the collector to perform arbitrary transformations of the LLVM IR:

設定すると、LLVMは、自動的に関数に入る時点でnullに各ルートを初期化します。これはほぼ確実にそれがクラッシュします訪れ初期化されていないポインタから、GCのスイープフェーズを、防ぐことができます。この初期化は、カスタム降下する前に、その2つは一緒に使用することができる起こる。

LLVMはまだ活性情報を計算していないので、初期化された1から初期化されていないスタックルートを区別する手段がありません。したがって、この機能はすべてのGCプラグインによって使用されるべきである。これはデフォルトで有効になっています。

組み込み関数の＃＃カスタム降下：CustomRoots、CustomReadBarriers、およびCustomWriteBarriersの<a name="custom-lowering-of-intrinsics-customroots-customreadbarriers-and-customwritebarriers">過去</ a>

バリアまたはスタックのルートの異常な処置を使用するGCのために、これらのフラグは、コレクタがLLVM IRの任意の変換を実行することができます：

```
class MyGC : public GCStrategy {
public:
  MyGC() {
    CustomRoots = true;
    CustomReadBarriers = true;
    CustomWriteBarriers = true;
  }

  virtual bool initializeCustomLowering(Module &M);
  virtual bool performCustomLowering(Function &F);
};
```

If any of these flags are set, then LLVM suppresses its default lowering for the corresponding intrinsics and instead calls performCustomLowering.

LLVM’s default action for each intrinsic is as follows:

llvm.gcroot: Leave it alone. The code generator must see it or the stack map will not be computed.
llvm.gcread: Substitute a load instruction.
llvm.gcwrite: Substitute a store instruction.
If CustomReadBarriers or CustomWriteBarriers are specified, then performCustomLowering must eliminate the corresponding barriers.

performCustomLowering must comply with the same restrictions as FunctionPass::runOnFunction Likewise, initializeCustomLowering has the same semantics as Pass::doInitialization(Module&)

The following can be used as a template:

これらのフラグのいずれかが設定されている場合は、LLVMは、対応する組み込み関数の降下、そのデフォルトを抑制し、その代わりにperformCustomLowering呼び出します。

次のようにそれぞれの組み込み関数のLLVMのデフォルトアクションは、次のとおりです。

llvm.gcroot：一人でそれを残す。コードジェネレータはそれを見る必要がありますまたはスタックマップが計算されることはありません。
llvm.gcread：ロード命令に置き換えてください。
llvm.gcwrite：ストア命令に置き換えてください。
CustomReadBarriersまたはCustomWriteBarriersが指定されている場合、その後performCustomLowering対応する障壁を撤廃しなければなりません。

performCustomLoweringはFunctionPassと同じ制限:: runOnFunction同様に従わなければならない、initializeCustomLoweringは峠と同じセマンティクス:: doInitializationを（モジュール＆）があります

以下のテンプレートとして使用することができる。

```
#include "llvm/IR/Module.h"
#include "llvm/IR/IntrinsicInst.h"

bool MyGC::initializeCustomLowering(Module &M) {
  return false;
}

bool MyGC::performCustomLowering(Function &F) {
  bool MadeChange = false;

  for (Function::iterator BB = F.begin(), E = F.end(); BB != E; ++BB)
    for (BasicBlock::iterator II = BB->begin(), E = BB->end(); II != E; )
      if (IntrinsicInst *CI = dyn_cast<IntrinsicInst>(II++))
        if (Function *F = CI->getCalledFunction())
          switch (F->getIntrinsicID()) {
          case Intrinsic::gcwrite:
            // Handle llvm.gcwrite.
            CI->eraseFromParent();
            MadeChange = true;
            break;
          case Intrinsic::gcread:
            // Handle llvm.gcread.
            CI->eraseFromParent();
            MadeChange = true;
            break;
          case Intrinsic::gcroot:
            // Handle llvm.gcroot.
            CI->eraseFromParent();
            MadeChange = true;
            break;
          }

  return MadeChange;
}
```

## Generating safe points: NeededSafePoints <a name="generating-safe-points-neededsafepoints"></a>

LLVM can compute four kinds of safe points:

LLVMは、セーフポイントの4種類を計算することができます:

```
namespace GC {
  /// PointKind - The type of a collector-safe point.
  ///
  enum PointKind {
    Loop,    //< Instr is a loop (backwards branch).
    Return,  //< Instr is a return instruction.
    PreCall, //< Instr is a call instruction.
    PostCall //< Instr is the return address of a call.
  };
}
```

A collector can request any combination of the four by setting the NeededSafePoints mask:

コレクタはNeededSafePointsマスクを設定することにより、4の任意の組み合わせを要求することができます：

```
MyGC::MyGC()  {
  NeededSafePoints = 1 << GC::Loop
                   | 1 << GC::Return
                   | 1 << GC::PreCall
                   | 1 << GC::PostCall;
}
```

It can then use the following routines to access safe points.

その後、安全なアクセスポイントに次のルーチンを使用することができます。

```
for (iterator I = begin(), E = end(); I != E; ++I) {
  GCFunctionInfo *MD = *I;
  size_t PointCount = MD->size();

  for (GCFunctionInfo::iterator PI = MD->begin(),
                                PE = MD->end(); PI != PE; ++PI) {
    GC::PointKind PointKind = PI->Kind;
    unsigned PointNum = PI->Num;
  }
}
```

Almost every collector requires PostCall safe points, since these correspond to the moments when the function is suspended during a call to a subroutine.

Threaded programs generally require Loop safe points to guarantee that the application will reach a safe point within a bounded amount of time, even if it is executing a long-running loop which contains no function calls.

Threaded collectors may also require Return and PreCall safe points to implement “stop the world” techniques using self-modifying code, where it is important that the program not exit the function without reaching a safe point (because only the topmost function has been patched).

関数はサブルーチンの呼び出し中に中断されたとき、これらは瞬間に対応以来、ほぼすべてのコレクタは、PostCallセーフポイントを必要とします。

スレッド化されたプログラムは、一般的にそれは関数呼び出しが含まれていない長時間実行ループを実行されている場合でもループセーフポイントは、アプリケーションが制限時間内で安全なポイントに到達することを保証する必要があります。

スレッド·コレクターはまたリターンとprecallがセーフポイントを実装する必要があり、それが（唯一の最上位の機能にパッチが適用されているので）、プログラムがセーフポイントに到達することなく、機能を終了しないことが重要で、自己修正コードを使用して技術、"世界を止める" 。

## アセンブリコードの発行: GCMetadataPrinter <a name="emitting-assembly-code-gcmetadataprinter"></a>

LLVM allows a plugin to print arbitrary assembly code before and after the rest of a module’s assembly code. At the end of the module, the GC can compile the LLVM stack map into assembly code. (At the beginning, this information is not yet computed.)

LLVMは、プラグインがモジュールのアセンブリコードの残りの部分の前後に任意のアセンブリコードを印刷することができます。モジュールの終了時に、GCは、アセンブリコードにLLVMスタックマップをコンパイルすることができます。 （開始時に、この情報がまだ計算されない。）

Since AsmWriter and CodeGen are separate components of LLVM, a separate abstract base class and registry is provided for printing assembly code, the GCMetadaPrinter and GCMetadataPrinterRegistry. The AsmWriter will look for such a subclass if the GCStrategy sets UsesMetadata:

AsmWriterとCodeGenはLLVMは、独立した抽象基底クラスとレジストリの別の構成要素であるため、印刷アセンブリコード、GCMetadaPrinterとGCMetadataPrinterRegistryために提供されていますGCStrategyがUsesMetadataを設定している場合AsmWriterは、そのようなサブクラスを探します：

```
MyGC::MyGC() {
  UsesMetadata = true;
}
```

This separation allows JIT-only clients to be smaller.

Note that LLVM does not currently have analogous APIs to support code generation in the JIT, nor using the object writers.

この分離は、JITのみのクライアントは小さくなることができます。

LLVMは現在JITのコード生成をサポートするために、類似したAPIを持っていないことに注意し、また、オブジェクトライターを使用。

```
// lib/MyGC/MyGCPrinter.cpp - Example LLVM GC printer

#include "llvm/CodeGen/GCMetadataPrinter.h"
#include "llvm/Support/Compiler.h"

using namespace llvm;

namespace {
  class LLVM_LIBRARY_VISIBILITY MyGCPrinter : public GCMetadataPrinter {
  public:
    virtual void beginAssembly(std::ostream &OS, AsmPrinter &AP,
                               const TargetAsmInfo &TAI);

    virtual void finishAssembly(std::ostream &OS, AsmPrinter &AP,
                                const TargetAsmInfo &TAI);
  };

  GCMetadataPrinterRegistry::Add<MyGCPrinter>
  X("mygc", "My bespoke garbage collector.");
}
```

The collector should use AsmPrinter and TargetAsmInfo to print portable assembly code to the std::ostream. The collector itself contains the stack map for the entire module, and may access the GCFunctionInfo using its own begin() and end() methods. Here’s a realistic example:

コレクタの std::ostream にポータブルなアセンブリコードをprintするためにAsmPrinterとTargetAsmInfoを使用する必要があります。コレクタ自体はモジュール全体のスタックマップが含まれており、その自身始まる使用GCFunctionInfo()とend()メソッドにアクセスすることができます。ここに現実的な例を示します：

```
#include "llvm/CodeGen/AsmPrinter.h"
#include "llvm/IR/Function.h"
#include "llvm/IR/DataLayout.h"
#include "llvm/Target/TargetAsmInfo.h"
#include "llvm/Target/TargetMachine.h"

void MyGCPrinter::beginAssembly(std::ostream &OS, AsmPrinter &AP,
                                const TargetAsmInfo &TAI) {
  // Nothing to do.
}

void MyGCPrinter::finishAssembly(std::ostream &OS, AsmPrinter &AP,
                                 const TargetAsmInfo &TAI) {
  // Set up for emitting addresses.
  const char *AddressDirective;
  int AddressAlignLog;
  if (AP.TM.getDataLayout()->getPointerSize() == sizeof(int32_t)) {
    AddressDirective = TAI.getData32bitsDirective();
    AddressAlignLog = 2;
  } else {
    AddressDirective = TAI.getData64bitsDirective();
    AddressAlignLog = 3;
  }

  // Put this in the data section.
  AP.SwitchToDataSection(TAI.getDataSection());

  // For each function...
  for (iterator FI = begin(), FE = end(); FI != FE; ++FI) {
    GCFunctionInfo &MD = **FI;

    // Emit this data structure:
    //
    // struct {
    //   int32_t PointCount;
    //   struct {
    //     void *SafePointAddress;
    //     int32_t LiveCount;
    //     int32_t LiveOffsets[LiveCount];
    //   } Points[PointCount];
    // } __gcmap_<FUNCTIONNAME>;

    // Align to address width.
    AP.EmitAlignment(AddressAlignLog);

    // Emit the symbol by which the stack map entry can be found.
    std::string Symbol;
    Symbol += TAI.getGlobalPrefix();
    Symbol += "__gcmap_";
    Symbol += MD.getFunction().getName();
    if (const char *GlobalDirective = TAI.getGlobalDirective())
      OS << GlobalDirective << Symbol << "\n";
    OS << TAI.getGlobalPrefix() << Symbol << ":\n";

    // Emit PointCount.
    AP.EmitInt32(MD.size());
    AP.EOL("safe point count");

    // And each safe point...
    for (GCFunctionInfo::iterator PI = MD.begin(),
                                     PE = MD.end(); PI != PE; ++PI) {
      // Align to address width.
      AP.EmitAlignment(AddressAlignLog);

      // Emit the address of the safe point.
      OS << AddressDirective
         << TAI.getPrivateGlobalPrefix() << "label" << PI->Num;
      AP.EOL("safe point address");

      // Emit the stack frame size.
      AP.EmitInt32(MD.getFrameSize());
      AP.EOL("stack frame size");

      // Emit the number of live roots in the function.
      AP.EmitInt32(MD.live_size(PI));
      AP.EOL("live root count");

      // And for each live root...
      for (GCFunctionInfo::live_iterator LI = MD.live_begin(PI),
                                         LE = MD.live_end(PI);
                                         LI != LE; ++LI) {
        // Print its offset within the stack frame.
        AP.EmitInt32(LI->StackOffset);
        AP.EOL("stack offset");
      }
    }
  }
}
```

# 参考文献 <a name="references"></a>

[Appel89] Runtime Tags Aren’t Necessary. Andrew W. Appel. Lisp and Symbolic Computation 19(7):703-705, July 1989.

[Goldberg91] Tag-free garbage collection for strongly typed programming languages. Benjamin Goldberg. ACM SIGPLAN PLDI‘91.

[Tolmach94] Tag-free garbage collection using explicit type parameters. Andrew Tolmach. Proceedings of the 1994 ACM conference on LISP and functional programming.

[Henderson2002] Accurate Garbage Collection in an Uncooperative Environment

indexnext |previous |LLVM Home | Documentation»
© Copyright 2003-2013, LLVM Project. Last updated on 2013-07-18. Created using Sphinx 1.1.3.