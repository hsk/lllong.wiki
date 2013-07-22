bitmap gcを導入したいので、smlsharpのソースを読んでみます。
まず、heap.hを読みます。
コメントを外すと以下のような関数が宣言されています。


```
#!c

#ifndef SMLSHARP__HEAP_H__
#define SMLSHARP__HEAP_H__
	void sml_heap_init(size_t min_size, size_t max_size);
	void sml_heap_free(void);
	void *sml_heap_thread_init(void);
	void sml_heap_thread_free(void *thread_heap);
#ifdef MULTITHREAD
	void sml_heap_thread_stw_hook(void *data);
#endif /* MULTITHREAD */
	void sml_heap_gc(void);
	SML_PRIMITIVE void *sml_alloc(unsigned int objsize, void *frame_pointer);
	SML_PRIMITIVE void sml_write(void *obj, void **writeaddr, void *new_value);

#endif /* SMLSHARP__HEAP_H__ */

```

sml_heap_initがヒープを確保し、sml_heap_freeで解放します。
sml_heap_thread_initで多分、スレッドを開始して、sml_heap_thread_freeでスレッドヒープを解放します。
マルチスレッド対応している場合は、sml_heap_thread_swt_hookも使うようです。

sml_heap_gcでgcを実行し、
sml_allocでメモリをアロケーションします。
sml_writeは何かプリント出力するんですかね。
※コメント読むとどうも違うみたいで、書き込むときに呼び出すみたいです。


```
#!c

/*
 * heap.h
 * @copyright (c) 2007, Tohoku University.
 * @author UENO Katsuhiro
 * @version $Id: heap.h,v 1.11 2008/12/10 03:23:23 katsu Exp $
 */
#ifndef SMLSHARP__HEAP_H__
#define SMLSHARP__HEAP_H__
```

ヘッダ部分ですね。

```
#!c

/*
 * In order to prevent name conflict, the name of all global symbols
 * defined in heap mangenement implementation must be started with
 * "sml_heap_", and so do macros with "HEAP_".
 */

```

すべてのグローバルシンボルの名前の競合を防止するために、名
 ヒープmangenementの実装で定義されているが使用して起動する必要があり
 "sml_heap_"など"HEAP_"でマクロを実行します。

```
#!c

/*
 * initialize the global heap.
 * min_size : hint of minimum and initial heap size in bytes.
 * max_size : hint of maximum heap size in bytes.
 * Implementation should allocate "size" bytes in total for initial heap.
 */
```

グローバルヒープを初期化します。
 * MIN_SIZE：バイトの最小値と初期ヒープサイズのヒント。
 * MAX_SIZE：バイト単位の最大ヒープ·サイズのヒント。
 *実装は、初期ヒープの合計"サイズ"バイトを割り当てる必要があります。

```
#!c
void sml_heap_init(size_t min_size, size_t max_size);

/*
 * finalize the global heap.
 */
```

グローバルヒープのファイナライズ

```
#!c
void sml_heap_free(void);

/*
 * setup thread-local heap of current thread.
 * It returns a pointer to thread-local heap structure.
 * NOTE: At the timing calling this function, thread management functions
 * such as sml_save_frame_pointer, sml_current_thread_heap, GIANT_LOCK,
 * and so on, is not available.
 */
```

スレッドローカルカレントスレッドのヒープのセットアップをします。
これは、スレッドローカルヒープ構造体へのポインタを返す。

注：この関数を呼び出すタイミングで、sml_save_frame_pointer、sml_current_thread_heap、GIANT_LOCK、のようなスレッド管理機能は使用できません。

```
#!c
void *sml_heap_thread_init(void);

/*
 * finalize the thread-local heap of current thread.
 */
```

スレッドローカルなカレントスレッドのヒープの終了処理

```
#!c
void sml_heap_thread_free(void *thread_heap);

/*
 * this function is called when a mutator thread is to be suspended
 * due to stop-the-world.
 * Note that this function is called for every thread-local storage,
 * not for every mutator. If the mutator A is already suspended at STW
 * signal, another running thread may call this function with A's data.
 */
```

ミューテータスレッドがストップ - 世界のために中断されるときに、この関数が呼び出されます。

 このファンクションは、すべてのミューテータのために、すべてのスレッドローカルストレージのためではないと呼ばれないことに注意してください。ミューテータがすでにSTW信号で中断された場合は、別の実行中のスレッドは、のデータを使用してこの関数を呼び出すことができます。

```
#!c
#ifdef MULTITHREAD
void sml_heap_thread_stw_hook(void *data);
#endif /* MULTITHREAD */

/*
 * Forcely start garbage collection.
 */
```

強制的にGCを開始します。

```
#!c
void sml_heap_gc(void);

/*
 * allocate an arbitrary heap object of current thread.
 */
```

現在のスレッドの任意のヒープオブジェクトを割り当てます。

```
#!c
SML_PRIMITIVE void *sml_alloc(unsigned int objsize, void *frame_pointer);

/*
 * update a pointer field of "obj" indicated by "writeaddr" with "new_value".
 * The heap implementation may perform additional tasks to keep track of
 * pointer updates.
 *
 * This function will be called with objects at both inside and outside
 * of heap. If "writeaddr" and/or "objaddr" is not in any heap, heap
 * implementation must call sml_global_barrier after update.
 */
```

"new_value"と "writeaddr"で示される"OBJ"のポインタフィールドを更新します。
ヒープ実装は、ポインタの更新を追跡するために追加のタスクを実行することができます。

この関数は、ヒープの内側と外側の両方にあるオブジェクトで呼び出されます。
"writeaddr"及び/又は "objaddr"は、任意のヒープ内にない場合は、ヒープ実装は、アップデート後sml_global_barrierを呼び出す必要があります。

```
#!c
SML_PRIMITIVE void sml_write(void *obj, void **writeaddr, void *new_value);

```

おしまい

```
#!c
#endif /* SMLSHARP__HEAP_H__ */

```


heap関数は、複数あるようです。
heap_malloc.c(71)が一番単純なやつです。
heap_cheney.c(709)
heap_otomo.c(1508)+heap_otomo.h(262)がそれぞれ研究した人の名前が使われているのだと思います。
heap_bitmap.c(2557)が実際に使われているものだと思います。

行数の少ない物から読んだ方が理解しやすいのだと思います。
