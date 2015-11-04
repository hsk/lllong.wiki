Definitions
Motivation
Intrinsics
'llvm.experimental.stackmap' Intrinsic
'llvm.experimental.patchpoint.*' Intrinsic
Stack Map Format
Stack Map Section
Stack Map Usage
Direct Stack Map Entries
Supported Architectures

## Definitions

In this document we refer to the "runtime" collectively as all components that serve as the LLVM client, including the LLVM IR generator, object code consumer, and code patcher.

このドキュメントでは、全てのコンポーネントがコレクトできるランタイムのリファレンスです。LLVMクライアントの、
LLVM IRジェネレータが含み、オブジェクトコードコンシューマー、そしてコードパッチャー。

A stack map records the location of live values at a particular instruction address. These live values do not refer to all the LLVM values live across the stack map. Instead, they are only the values that the runtime requires to be live at this point. For example, they may be the values the runtime will need to resume program execution at that point independent of the compiled function containing the stack map.

スタックマップは記録します。位置情報を、生きている変数の、実質的な命令のアドレスの。
これらの生きている変数は、参照していません。全てのLLVMの変数の生きている、スタックマップ。すなわち、彼らはただ単に、値です。ランタイムが必要としている生きた情報を示す。例えば、彼らは値かもしれません。ランタイムが必要とするであろう。リジュームプログラム実行から、ポイントが依存している、コンパイルされた関数が含むスタックマップの。

LLVM emits stack map data into the object code within a designated :ref:`stackmap-section`. This stack map data contains a record for each stack map. The record stores the stack map's instruction address and contains a entry for each mapped value. Each entry encodes a value's location as a register, stack offset, or constant.

LLVMは出力します。スタックマップデータを、オブジェクトコード中に、スタックマップセクションとして設計された。このスタックマップデータは含みます。レコードを、各スタックマップのために。このレコードは保持します。スタックマップ命令アドレス、そして含みます。エントリを、各マップされた値のために。各エントリはエンコードします。値のロケーションを、レジスタ、スタックオフセット、もしくはコンスタントのような。

A patch point is an instruction address at which space is reserved for patching a new instruction sequence at run time. Patch points look much like calls to LLVM. They take arguments that follow a calling convention and may return a value. They also imply stack map generation, which allows the runtime to locate the patchpoint and find the location of live values at that point.

パッチポイントはインストラクションアドレスです。空間が保持された。パッチングのために、新しい命令シーケンスの、ランタイム時に。パッチポイントはルクックマッチライク呼び出しします。LLVMから。彼らは取ります。アーギュメントを。フォローしている呼ばれるコンベンション、そして返すかもしれない変数。彼らは大体実装する、スタックマップのを生成する事、which許す、ランタイム、to パッチングポイントの位置、そして検索する位置情報、生きている変数の、それらのポイントに。

Motivation

モチベーション

This functionality is currently experimental but is potentially useful in a variety of settings, the most obvious being a runtime (JIT) compiler. Example applications of the patchpoint intrinsics are implementing an inline call cache for polymorphic method dispatch or optimizing the retrieval of properties in dynamically typed languages such as JavaScript.

この機能は玄奥実験的ですが、実質的に使えます、良い感じに、設定の、多くのランタイムでも使えてるような。例えば応用、パッチポイントの、intrinsicsは実装しています。インラインコールキャッシュを、ポリモーフィックメソッドディスパッチのために、または最適化しています、retrievalを、性質の、動的な型付けされた言語、JavaScriptのような。

google: この機能は現在実験段階ですが、設定は、最も明白であるランタイム（JIT）コンパイラの様々な潜在的に有用です。patchpoint組み込み関数の応用例としては、ポリモーフィックメソッドのディスパッチのインライン呼び出しキャッシュを実装するか、JavaScriptなどの動的型付け言語のプロパティの検索を最適化しています。

The intrinsics documented here are currently used by the JavaScript compiler within the open source WebKit project, see the FTL JIT, but they are designed to be used whenever stack maps or code patching are needed. Because the intrinsics have experimental status, compatibility across LLVM releases is not guaranteed.

intrinsicsはここでドキュメントしてます。現状の使われている、JavaScriptコンパイラから、オープンソースWebKitプロジェクト内で、FTL JITを参照、しかし、彼らは設計されています。to be used whenever スタックマップ もしくはコードパッチングを必要に応じてしています。なぜならば、intrinsicsは実験的ステータスなので、コンパチビリティはLLVMリリースでとるけど、guaranteedではない。

google: ここで説明する組み込み関数は、現在参照して、オープンソースのWebKitプロジェクト内のJavaScriptコンパイラで使用されているのFTL JITを、しかし、彼らは、スタックマップまたはコードのパッチ適用が必要なときはいつでも使用できるように設計されています。組み込み関数は、実験的なステータスを持っているので、LLVMのリリース間での互換性は保証されません。

The stack map functionality described in this document is separate from the functionality described in :ref:`stack-map`. GCFunctionMetadata provides the location of pointers into a collected heap captured by the GCRoot intrinsic, which can also be considered a "stack map". Unlike the stack maps defined above, the GCFunctionMetadata stack map interface does not provide a way to associate live register values of arbitrary type with an instruction address, nor does it specify a format for the resulting stack map. The stack maps described here could potentially provide richer information to a garbage collecting runtime, but that usage will not be discussed in this document.

スタックマップ機能は含まれている、このドキュメント内は、分けられている、機能の説明から、[スタックマップの章](#stack-map-section)の。GCFunctionMetadataプロバイドしている。位置情報を、ポインタの、コレクトされたヒープ内にキャプチャされた、GCRoot intrinsicから、which できるalso be "stack map"コンシダーと。にてないstackmapsの定義はabove、このarbitrary型、インストラクションアドレスとともに、norはこれ、特殊なフォーマット、結果のスタックマップから。スタックマップはここで説明していた、ガーベジコレクションをランタイムにリッチな情報ポテンシャルがあるできることを、しかし使い方は考察されてない。このドキュメントで。


google: この文書に記載されたスタックマップの機能はで説明した機能とは別の は：ref： `スタックmap`。GCFunctionMetadataはまた、「スタックマップ」と考えることができる固有のGCRootによって捕捉収集ヒープへのポインタの位置を提供します。上記で定義されたスタックマップとは異なり、GCFunctionMetadataスタックマップインタフェースは、命令アドレスと任意の型のライブレジスタ値を関連付けるための方法を提供していません。また、その結果、スタックマップの形式を指定しません。ここで説明するスタックマップは、潜在的にガベージコレクションの実行時 ​​に、より豊かな情報を提供することもできますが、その使用方法は、本書で説明されることはありません。



# Stack Map Section<a name="stack-map"></a>

A JIT compiler can easily access this section by providing its own memory manager via the LLVM C API LLVMCreateSimpleMCJITMemoryManager(). When creating the memory manager, the JIT provides a callback: LLVMMemoryManagerAllocateDataSectionCallback(). When LLVM creates this section, it invokes the callback and passes the section name. The JIT can record the in-memory address of the section at this time and later parse it to recover the stack map data.

On Darwin, the stack map section name is “__llvm_stackmaps”. The segment name is “__LLVM_STACKMAPS”.