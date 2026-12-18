[← 返回目录](2026/jni-guide-zh/README.md)

# 第 5 章：调用 API

> 翻译自：[Java Native Interface Specification: 5 - The Invocation API](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/invocation.html)

调用 API（Invocation API）允许软件厂商把 Java 虚拟机加载进任意本地应用程序。厂商无需链接 Java 虚拟机源代码，就能交付支持 Java 的应用程序。

本章先概述调用 API，随后给出所有调用 API 函数的参考页面。本章涵盖以下主题：

- [概述](#overview)
  - [创建虚拟机](#creating-the-vm)
  - [附加到虚拟机](#attaching-to-the-vm)
  - [从虚拟机分离](#detaching-from-the-vm)
  - [卸载虚拟机](#unloading-the-vm)
- [库与版本管理](#library-and-version-management)
  - [对静态链接库的支持](#support-for-statically-linked-libraries)
  - [库生命周期函数钩子](#library-lifecycle-function-hooks)
  - [JNI_OnLoad](#jni_onload)
  - [JNI_OnUnload](#jni_onunload)
  - [JNI_OnLoad_L](#jni_onload_l)
  - [JNI_OnUnload_L](#jni_onunload_l)
- [调用 API 函数](#invocation-api-functions)
  - [JNI_GetDefaultJavaVMInitArgs](#jni_getdefaultjavavminitargs)
  - [JNI_GetCreatedJavaVMs](#jni_getcreatedjavavms)
  - [JNI_CreateJavaVM](#jni_createjavavm)
  - [DestroyJavaVM](#destroyjavavm)
  - [AttachCurrentThread](#attachcurrentthread)
  - [AttachCurrentThreadAsDaemon](#attachcurrentthreadasdaemon)
  - [DetachCurrentThread](#detachcurrentthread)
  - [GetEnv](#getenv)

## 概述 <a id="overview"></a>

下面的代码示例说明了如何使用调用 API 中的函数。在这个示例中，C++ 代码创建一个 Java 虚拟机并调用一个名为 `Main.test` 的静态方法。为清晰起见，我们省略了错误检查。

```
#include <jni.h>       /* where everything is defined */
...
JavaVM *jvm;       /* denotes a Java VM */
JNIEnv *env;       /* pointer to native method interface */
JavaVMInitArgs vm_args; /* JDK/JRE 10 VM initialization arguments */
JavaVMOption* options = new JavaVMOption[1];
options[0].optionString = "-Djava.class.path=/usr/lib/java";
vm_args.version = JNI_VERSION_10;
vm_args.nOptions = 1;
vm_args.options = options;
vm_args.ignoreUnrecognized = false;
/* load and initialize a Java VM, return a JNI interface
 * pointer in env */
JNI_CreateJavaVM(&jvm, (void**)&env, &vm_args);
delete options;
/* invoke the Main.test method using the JNI */
jclass cls = env->FindClass("Main");
jmethodID mid = env->GetStaticMethodID(cls, "test", "(I)V");
env->CallStaticVoidMethod(cls, mid, 100);
/* We are done. */
jvm->DestroyJavaVM();
```

这个示例使用了 API 中的三个函数。调用 API 允许本地应用程序使用 JNI 接口指针来访问虚拟机特性。其设计类似于 Netscape 的 JRI 嵌入接口。

### 创建虚拟机 <a id="creating-the-vm"></a>

`JNI_CreateJavaVM()` 函数加载并初始化一个 Java 虚拟机，并返回指向 JNI 接口指针的指针。调用 `JNI_CreateJavaVM()` 的线程被视为*主线程*。

*注意：* 取决于操作系统，原始进程线程（primordial process thread）可能受到特殊处理，从而影响其作为普通 Java 线程正常工作的能力（例如栈大小受限，以及能够抛出 `StackOverflowError`）。强烈建议不要使用原始线程来加载 Java 虚拟机，而是为此专门创建一个新线程。

### 附加到虚拟机 <a id="attaching-to-the-vm"></a>

JNI 接口指针（`JNIEnv`）只在当前线程中有效。如果另一个线程需要访问 Java 虚拟机，它必须首先调用 `AttachCurrentThread()` 把自身附加到虚拟机，并获得一个 JNI 接口指针。一旦附加到虚拟机，本地线程就会像在本地方法中运行的普通 Java 线程一样工作，唯一的例外是调用[调用方敏感方法](2026/jni-guide-zh/02-设计概览.md#calling-caller-sensitive-methods)时没有 Java 调用方。本地线程保持附加到虚拟机的状态，直到它调用 `DetachCurrentThread()` 把自身分离。

被附加的线程应当具有足够的栈空间来执行合理数量的工作。每个线程的栈空间分配是特定于操作系统的。例如，使用 pthreads 时，栈大小可以在传给 `pthread_create` 的 `pthread_attr_t` 参数中指定。

### 从虚拟机分离 <a id="detaching-from-the-vm"></a>

附加到虚拟机的本地线程在退出前必须调用 `DetachCurrentThread()` 把自身分离。如果调用栈上还有 Java 方法，线程就不能把自身分离。

### 卸载虚拟机 <a id="unloading-the-vm"></a>

`JNI_DestroyJavaVM()` 函数卸载一个 Java 虚拟机。

虚拟机等到当前线程是唯一的非守护用户线程后才真正卸载。用户线程包括 Java 线程和已附加的本地线程。存在这一限制是因为 Java 线程或已附加的本地线程可能持有系统资源，例如锁、窗口等等。`VM` 无法自动释放这些资源。通过限制当前线程在虚拟机卸载时成为唯一正在运行的线程，释放任意线程所持有的系统资源的负担就落在了程序员身上。

## 库与版本管理 <a id="library-and-version-management"></a>

本地库既可以是动态链接的，也可以是静态链接的。库与虚拟机映像组合的方式取决于实现。对于库被视为已加载，`System.loadLibrary` 或等效 API 必须成功，这对动态链接库乃至静态链接库都适用。

一旦本地库被加载，它对所有类加载器都可见。因此，不同类加载器中的两个类可能与同一个本地方法链接。这导致两个问题：

- 一个类可能错误地与不同类加载器中同名类所加载的本地库链接。
- 本地方法很容易混合来自不同类加载器的类。这破坏了类加载器所提供的名称空间隔离，并导致类型安全问题。

每个类加载器管理它自己的本地库集合。**同一个 JNI 本地库不能被加载到多于一个类加载器中。** 这样做会导致抛出 `UnsatisfiedLinkError`。例如，`System.loadLibrary` 在用于把同一个本地库加载到两个类加载器时，会抛出 `UnsatisfiedLinkError`。这种方法的好处是：

- 基于类加载器的名称空间隔离在本地库中得以保留。本地库无法轻易混合来自不同类加载器的类。
- 此外，当对应的类加载器被垃圾收集时，本地库可以被卸载。

### 对静态链接库的支持 <a id="support-for-statically-linked-libraries"></a>

以下规则适用于静态链接库，在下述示例中静态链接库名为 'L'：

- 一个其映像已与虚拟机组合的库 'L'，当且仅当该库导出名为 `JNI_OnLoad_L` 的函数时，才被定义为静态链接。
- 如果一个静态链接库 L 导出了名为 `JNI_OnLoad_L` 的函数以及名为 `JNI_OnLoad` 的函数，则 `JNI_OnLoad` 函数将被忽略。
- 如果一个库 L 是静态链接的，那么在首次调用 `System.loadLibrary("L")` 或等效 API 时，将以与 `JNI_OnLoad` 函数所指定相同的参数和期望返回值调用 `JNI_OnLoad_L` 函数。
- 一个静态链接的库 L 将禁止同名的库被动态加载。
- 当包含静态链接本地库 L 的类加载器被垃圾收集时，如果该库导出了 `JNI_OnUnload_L` 函数，虚拟机将调用该函数。
- 如果一个静态链接库 L 导出了名为 `JNI_OnUnload_L` 的函数以及名为 `JNI_OnUnload` 的函数，则 `JNI_OnUnload` 函数将被忽略。

程序员还可以调用 JNI 函数 `RegisterNatives()` 来注册与某个类关联的本地方法。`RegisterNatives()` 函数对于静态链接函数特别有用。

如果动态链接库定义了 `JNI_OnLoad_L` 和/或 `JNI_OnUnload_L` 函数，这些函数将被忽略。

### 库生命周期函数钩子 <a id="library-lifecycle-function-hooks"></a>

为便于版本控制和资源管理，JNI 库可以定义*加载*和*卸载*函数钩子。这些函数的命名取决于库是动态链接还是静态链接。

### JNI_OnLoad <a id="jni_onload"></a>

`jint JNI_OnLoad(JavaVM *vm, void *reserved);`

由动态链接库定义的可选函数。当本地库被加载时（例如通过 `System.loadLibrary`），虚拟机会调用 `JNI_OnLoad`。

为了使用在某个 JNI API 版本中定义的函数，`JNI_OnLoad` 必须返回一个至少定义该版本的常量。例如，希望使用 JDK 1.4 中引入的 `AttachCurrentThreadAsDaemon` 函数的库，需要至少返回 `JNI_VERSION_1_4`。如果本地库没有导出 `JNI_OnLoad` 函数，虚拟机假定该库只需要 JNI 版本 `JNI_VERSION_1_1`。如果虚拟机无法识别 `JNI_OnLoad` 返回的版本号，虚拟机将卸载该库，并表现得如同该库从未被加载过一样。

链接：

从包含本地方法实现的动态链接本地库中导出。

参数：

`vm`：指向当前虚拟机结构的指针。

`reserved`：未使用的指针。

返回值：

返回所需的 `JNI_VERSION` 常量（另见 `GetVersion`）。

### JNI_OnUnload <a id="jni_onunload"></a>

`void JNI_OnUnload(JavaVM *vm, void *reserved);`

由动态链接库定义的可选函数。当包含该本地库的类加载器被垃圾收集时，虚拟机会调用 `JNI_OnUnload`。

此函数可用于执行清理操作。由于此函数在未知的上下文中（例如从终结器中）被调用，程序员应保守地使用 Java 虚拟机服务，并避免任意的 Java 回调。

链接：

从包含本地方法实现的动态链接本地库中导出。

参数：

`vm`：指向当前虚拟机结构的指针。

`reserved`：未使用的指针。

### JNI_OnLoad_L <a id="jni_onload_l"></a>

`jint JNI_Onload_<L>(JavaVM *vm, void *reserved);`

**必须由静态链接库定义**的强制函数。

如果名为 'L' 的库是静态链接的，那么在首次调用 `System.loadLibrary("L")` 或等效 API 时，将以与 `JNI_OnLoad` 函数所指定相同的参数和期望返回值调用 `JNI_OnLoad_L` 函数。`JNI_OnLoad_L` 必须返回本地库所需的 JNI 版本。该版本必须为 `JNI_VERSION_1_8` 或更高。如果虚拟机无法识别 `JNI_OnLoad_L` 返回的版本号，虚拟机将表现得如同该库从未被加载过一样。

链接：

从包含本地方法实现的静态链接本地库中导出。

参数：

`vm`：指向当前虚拟机结构的指针。

`reserved`：未使用的指针。

返回值：

返回所需的 `JNI_VERSION` 常量（另见 `GetVersion`）。返回的最低版本至少为 `JNI_VERSION_1_8`。

起始版本：

JDK/JRE 1.8

### JNI_OnUnload_L <a id="jni_onunload_l"></a>

`void JNI_OnUnload_<L>(JavaVM *vm, void *reserved);`

由静态链接库定义的可选函数。当包含静态链接本地库 'L' 的类加载器被垃圾收集时，如果该库导出了 `JNI_OnUnload_L` 函数，虚拟机将调用它。

此函数可用于执行清理操作。由于此函数在未知的上下文中（例如从终结器中）被调用，程序员应保守地使用 Java 虚拟机服务，并避免任意的 Java 回调。

链接：

从包含本地方法实现的静态链接本地库中导出。

参数：

`vm`：指向当前虚拟机结构的指针。

`reserved`：未使用的指针。

起始版本：

JDK/JRE 1.8

信息性说明：

加载本地库这一行为，是把该库及其本地入口点让 Java 虚拟机和运行时知晓并注册的完整过程。请注意，仅执行操作系统层面的操作来加载本地库（例如在 UNIX(R) 系统上执行 `dlopen`）并不能完全达成这一目标。通常由 Java 类加载器调用本地函数来执行对宿主操作系统的调用，后者把库加载进内存并返回该本地库的句柄。该句柄会被保存，并在后续搜索本地库入口点时使用。一旦成功返回句柄，Java 本地类加载器就完成加载过程，以注册该库。

## 调用 API 函数 <a id="invocation-api-functions"></a>

`JavaVM` 类型是指向调用 API 函数表的指针。下面的代码示例展示了这个函数表。

```
typedef const struct JNIInvokeInterface *JavaVM;

const struct JNIInvokeInterface ... = {
    NULL,
    NULL,
    NULL,

    DestroyJavaVM,
    AttachCurrentThread,
    DetachCurrentThread,

    GetEnv,

    AttachCurrentThreadAsDaemon
};
```

注意，三个调用 API 函数 `JNI_GetDefaultJavaVMInitArgs()`、`JNI_GetCreatedJavaVMs()` 和 `JNI_CreateJavaVM()` 不属于 JavaVM 函数表。这些函数可以在没有预先存在的 `JavaVM` 结构的情况下使用。

### JNI_GetDefaultJavaVMInitArgs <a id="jni_getdefaultjavavminitargs"></a>

`jint JNI_GetDefaultJavaVMInitArgs(void *vm_args);`

返回 Java 虚拟机的默认配置。在调用此函数之前，本地代码必须把 vm_args->version 字段设置为其期望虚拟机支持的 JNI 版本。此函数返回后，vm_args->version 将被设置为虚拟机实际支持的 JNI 版本。

链接：

从实现 Java 虚拟机的本地库中导出。

参数：

`vm_args`：指向 `JavaVMInitArgs` 结构的指针，默认参数被填入其中，不得为 `NULL`。

返回值：

如果请求的版本受支持，返回 `JNI_OK`；如果请求的版本不受支持，返回 JNI 错误码（负数）。

### JNI_GetCreatedJavaVMs <a id="jni_getcreatedjavavms"></a>

`jint JNI_GetCreatedJavaVMs(JavaVM **vmBuf, jsize bufLen, jsize *nVMs);`

返回所有已经创建的 Java 虚拟机。指向虚拟机的指针按创建顺序写入缓冲区 vmBuf。最多写入 bufLen 个条目。已创建虚拟机的总数在 *nVMs 中返回。

不支持在单个进程中创建多个虚拟机。

链接：

从实现 Java 虚拟机的本地库中导出。

参数：

`vmBuf`：指向将放置虚拟机结构的缓冲区的指针，不得为 `NULL`。

`bufLen`：缓冲区的长度。

`nVMs`：指向一个整数的指针。可以为 `NULL` 值。

返回值：

成功返回 `JNI_OK`；失败返回适当的 JNI 错误码（负数）。

### JNI_CreateJavaVM <a id="jni_createjavavm"></a>

`jint JNI_CreateJavaVM(JavaVM **p_vm, void **p_env, void *vm_args);`

加载并初始化一个 Java 虚拟机。当前线程成为主线程。把 `env` 参数设置为主线程的 JNI 接口指针。

不支持在单个进程中创建多个虚拟机。

`JNI_CreateJavaVM` 的第二个参数始终是指向 `JNIEnv *` 的指针，而第三个参数是指向 `JavaVMInitArgs` 结构的指针，该结构使用选项字符串来编码任意的虚拟机启动选项：

```
typedef struct JavaVMInitArgs {
    jint version;

    jint nOptions;
    JavaVMOption *options;
    jboolean ignoreUnrecognized;
} JavaVMInitArgs;
```

`options` 字段是如下类型的数组：

```
typedef struct JavaVMOption {
    char *optionString;  /* the option as a string in the default platform encoding */
    void *extraInfo;
} JavaVMOption;
```

数组的大小由 `JavaVMInitArgs` 中的 nOptions 字段表示。如果 `ignoreUnrecognized` 为 `JNI_TRUE`，`JNI_CreateJavaVM` 会忽略所有以 "`-X`" 或 "`_`" 开头的无法识别的选项字符串。如果 `ignoreUnrecognized` 为 `JNI_FALSE`，`JNI_CreateJavaVM` 一旦遇到任何无法识别的选项字符串就返回 `JNI_ERR`。所有 Java 虚拟机都必须识别以下标准选项集：

| optionString | 含义 |
| --- | --- |
| `-D<name>=<value>` | 设置系统属性 |
| `-verbose[:class\|gc\|jni]` | 启用详细输出。选项后面可以跟一个逗号分隔的名称列表，指示虚拟机会打印哪类消息。例如，"`-verbose:gc,class`" 指示虚拟机打印 GC 和类加载相关的消息。标准名称包括：`gc`、`class` 和 `jni`。所有非标准（虚拟机特定的）名称必须以 "`X`" 开头。 |
| `vfprintf` | `extraInfo` 是指向 `vfprintf` 钩子的指针。 |
| `exit` | `extraInfo` 是指向 `exit` 钩子的指针。 |
| `abort` | `extraInfo` 是指向 `abort` 钩子的指针。 |

与模块相关的选项 `--add-reads`、`--add-exports`、`--add-opens`、`--add-modules`、`--limit-modules`、`--module-path`、`--patch-module` 和 `--upgrade-module-path` 必须使用其 "option=value" 格式而不是 "option value" 格式作为选项字符串传入。（注意 "option" 与 "value" 之间必需的 `=`。）例如，要把 `java.management/sun.management` 导出到 `ALL-UNNAMED`，传入选项字符串 `"--add-exports=java.management/sun.management=ALL-UNNAMED"`。

此外，每个虚拟机实现可以支持自己的一组非标准选项字符串。非标准选项名称必须以 "`-X`" 或下划线（"`_`"）开头。例如，JDK/JRE 支持 `-Xms` 和 `-Xmx` 选项，允许程序员指定初始和最大堆大小。以 "`-X`" 开头的选项可以从 "`java`" 命令行访问。

下面是在 JDK/JRE 中创建 Java 虚拟机的示例代码：

```
JavaVMInitArgs vm_args;
JavaVMOption options[4];

options[0].optionString = "-Djava.compiler=NONE";           /* disable JIT */
options[1].optionString = "-Djava.class.path=c:\myclasses"; /* user classes */
options[2].optionString = "-Djava.library.path=c:\mylibs";  /* set native library path */
options[3].optionString = "-verbose:jni";                   /* print JNI-related messages */

vm_args.version = JNI_VERSION_1_2;
vm_args.options = options;
vm_args.nOptions = 4;
vm_args.ignoreUnrecognized = TRUE;

/* Note that in the JDK/JRE, there is no longer any need to call
 * JNI_GetDefaultJavaVMInitArgs.
 */
res = JNI_CreateJavaVM(&vm, (void **)&env, &vm_args);
if (res < 0) ...
```

链接：

从实现 Java 虚拟机的本地库中导出。

参数：

`p_vm`：指向存放结果虚拟机结构的位置的指针，不得为 `NULL`。

`p_env`：指向存放主线程 JNI 接口指针的位置的指针，不得为 `NULL`。

`vm_args`：Java 虚拟机初始化参数，不得为 `NULL`。

返回值：

成功返回 `JNI_OK`；失败返回适当的 JNI 错误码（负数）。

### DestroyJavaVM <a id="destroyjavavm"></a>

```
jint DestroyJavaVM(JavaVM *vm);
```

卸载 Java 虚拟机并回收其资源。

任何线程，无论是否已附加，都可以调用此函数。如果当前线程已附加，虚拟机等待直到当前线程是唯一的非守护用户级 Java 线程。如果当前线程未附加，虚拟机先附加当前线程，然后等待直到当前线程是唯一的非守护用户级线程。

链接：

在 JavaVM 接口函数表中的索引 3。

参数：

`vm`：将被销毁的 Java 虚拟机，不得为 `NULL`。

返回值：

成功返回 `JNI_OK`；失败返回适当的 JNI 错误码（负数）。

不支持卸载虚拟机。

### AttachCurrentThread <a id="attachcurrentthread"></a>

`jint AttachCurrentThread(JavaVM *vm, void **p_env, void *thr_args);`

把当前线程附加到一个 Java 虚拟机。在 `JNIEnv` 参数中返回一个 JNI 接口指针。

试图附加一个已经附加的线程是空操作。

一个本地线程不能同时附加到两个 Java 虚拟机。

当线程附加到虚拟机时，上下文类加载器是引导加载器。

链接：

在 JavaVM 接口函数表中的索引 4。

参数：

`vm`：当前线程将附加到的虚拟机，不得为 `NULL`。

`p_env`：指向存放当前线程 JNI 接口指针的位置的指针，不得为 `NULL`。

`thr_args`：可以是 NULL，或是指向 `JavaVMAttachArgs` 结构的指针，用于指定附加信息：

`AttachCurrentThread` 的第二个参数始终是指向 `JNIEnv` 的指针。`AttachCurrentThread` 的第三个参数已被保留，应设置为 `NULL`。

你传入一个指向以下结构的指针来指定附加信息：

```
typedef struct JavaVMAttachArgs {
    jint version;
    char *name;    /* the name of the thread as a modified UTF-8 string, or NULL */
    jobject group; /* global ref of a ThreadGroup object, or NULL */
} JavaVMAttachArgs
```

返回值：

成功返回 `JNI_OK`；失败返回适当的 JNI 错误码（负数）。

### AttachCurrentThreadAsDaemon <a id="attachcurrentthreadasdaemon"></a>

`jint AttachCurrentThreadAsDaemon(JavaVM* vm, void** penv, void* args);`

语义与 `AttachCurrentThread` 相同，但新创建的 `java.lang.Thread` 实例是*守护*线程。

如果该线程已经通过 `AttachCurrentThread` 或 `AttachCurrentThreadAsDaemon` 附加，则此例程只是把 `penv` 所指向的值设置为当前线程的 `JNIEnv`。在这种情况下，`AttachCurrentThread` 和此例程都不会对该线程的*守护*状态产生任何影响。

链接：

在 JavaVM 接口函数表中的索引 7。

参数：

`vm`：当前线程将附加到的虚拟机实例，不得为 `NULL`。

`penv`：指向存放当前线程 `JNIEnv` 接口指针的位置的指针。

`args`：指向 `JavaVMAttachArgs` 结构的指针。可以为 `NULL` 值。

返回值：

成功返回 `JNI_OK`；失败返回适当的 JNI 错误码（负数）。

### DetachCurrentThread <a id="detachcurrentthread"></a>

`jint DetachCurrentThread(JavaVM *vm);`

把当前线程从一个 Java 虚拟机分离。该线程持有的所有 Java 监视器都被释放。所有等待该线程终止的 Java 线程都会被通知。

主线程可以从虚拟机分离。

试图分离一个未附加的线程是空操作。

如果调用 `DetachCurrentThread` 时有未决异常，虚拟机可以选择报告其存在。

链接：

在 JavaVM 接口函数表中的索引 5。

参数：

`vm`：当前线程将从其分离的虚拟机，不得为 `NULL`。

返回值：

成功返回 `JNI_OK`；失败返回适当的 JNI 错误码（负数）。

### GetEnv <a id="getenv"></a>

`jint GetEnv(JavaVM *vm, void **env, jint version);`

链接：

在 JavaVM 接口函数表中的索引 6。

参数：

`vm`：将从中获取接口的虚拟机实例，不得为 `NULL`。

`env`：指向存放当前线程 JNI 接口指针的位置的指针，不得为 `NULL`。

`version`：请求的 JNI 版本。

返回值：

如果当前线程未附加到虚拟机，把 `*env` 设置为 `NULL`，并返回 `JNI_EDETACHED`。如果指定的版本不受支持，把 `*env` 设置为 `NULL`，并返回 `JNI_EVERSION`。否则，把 `*env` 设置为适当的接口，并返回 `JNI_OK`。
