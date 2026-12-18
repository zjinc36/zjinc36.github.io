[← 返回目录](2026/jni-guide-zh/README.md)

# 第 4 章：JNI 函数

> 翻译自：[Java Native Interface Specification: 4 - JNI Functions](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/functions.html)

本章是 JNI 函数的参考章节。它提供了所有 JNI 函数的完整列表，并给出了 JNI 函数表的精确布局。

注意术语"必须（must）"用于描述对 JNI 程序员的限制。例如，当你看到某个 JNI 函数*必须*接收一个非 NULL 对象时，确保不向该 JNI 函数传递 NULL 是你的责任。因此，JNI 实现不需要在该 JNI 函数中执行 NULL 指针检查。在明确不允许时传递 NULL，可能导致意外的异常或致命崩溃。

对于定义中既可能返回 `NULL`、又可能在出错时抛出异常的函数，实现可以选择只返回 `NULL` 来表示错误，而不抛出任何异常。例如，JNI 实现可能认为"内存不足"是暂时性的，因而不希望抛出 `OutOfMemoryError`，因为这看起来是致命的（JDK API `java.lang.Error` 文档：*"表示合理的应用程序不应试图捕获的严重问题"*）。

本章部分内容改编自 Netscape 的 JRI 文档。

参考材料按用途对函数分组。参考章节按以下功能领域组织：

- [接口函数表](#interface-function-table)
- [常量](#constants)
  - [布尔值](#boolean-values)
  - [返回码](#return-codes)
- [版本信息](#version-information)
  - [GetVersion](#getversion)
  - [版本常量](#version-constants)
- [类操作](#class-operations)
  - [DefineClass](#defineclass)
  - [FindClass](#findclass)
  - [GetSuperclass](#getsuperclass)
  - [IsAssignableFrom](#isassignablefrom)
- [模块操作](#module-operations)
  - [GetModule](#getmodule)
- [异常](#exceptions)
  - [Throw](#throw)
  - [ThrowNew](#thrownew)
  - [ExceptionOccurred](#exceptionoccurred)
  - [ExceptionDescribe](#exceptiondescribe)
  - [ExceptionClear](#exceptionclear)
  - [FatalError](#fatalerror)
  - [ExceptionCheck](#exceptioncheck)
- [全局引用与局部引用](#global-and-local-references)
  - [全局引用](#global-references)
  - [NewGlobalRef](#newglobalref)
  - [DeleteGlobalRef](#deleteglobalref)
  - [局部引用](#local-references)
  - [DeleteLocalRef](#deletelocalref)
  - [EnsureLocalCapacity](#ensurelocalcapacity)
  - [PushLocalFrame](#pushlocalframe)
  - [PopLocalFrame](#poplocalframe)
  - [NewLocalRef](#newlocalref)
- [弱全局引用](#weak-global-references)
  - [NewWeakGlobalRef](#newweakglobalref)
  - [DeleteWeakGlobalRef](#deleteweakglobalref)
- [对象操作](#object-operations)
  - [AllocObject](#allocobject)
  - [NewObject, NewObjectA, NewObjectV](#newobject-newobjecta-newobjectv)
  - [GetObjectClass](#getobjectclass)
  - [GetObjectRefType](#getobjectreftype)
  - [IsInstanceOf](#isinstanceof)
  - [IsSameObject](#issameobject)
- [访问对象的字段](#accessing-fields-of-objects)
  - [GetFieldID](#getfieldid)
  - [Get<type>Field 系列例程](#gettypefield-routines)
  - [Set<type>Field 系列例程](#settypefield-routines)
- [调用实例方法](#calling-instance-methods)
  - [GetMethodID](#getmethodid)
  - [Call<type>Method 系列例程、Call<type>MethodA 系列例程、Call<type>MethodV 系列例程](#calltypemethod-routines-calltypemethoda-routines-calltypemethodv-routines)
  - [CallNonvirtual<type>Method 系列例程、CallNonvirtual<type>MethodA 系列例程、CallNonvirtual<type>MethodV 系列例程](#callnonvirtualtypemethod-routines-callnonvirtualtypemethoda-routines-callnonvirtualtypemethodv-routines)
- [访问静态字段](#accessing-static-fields)
  - [GetStaticFieldID](#getstaticfieldid)
  - [GetStatic<type>Field 系列例程](#getstatictypefield-routines)
  - [SetStatic<type>Field 系列例程](#setstatictypefield-routines)
- [调用静态方法](#calling-static-methods)
  - [GetStaticMethodID](#getstaticmethodid)
  - [CallStatic<type>Method 系列例程、CallStatic<type>MethodA 系列例程、CallStatic<type>MethodV 系列例程](#callstatictypemethod-routines-callstatictypemethoda-routines-callstatictypemethodv-routines)
- [字符串操作](#string-operations)
  - [NewString](#newstring)
  - [GetStringLength](#getstringlength)
  - [GetStringChars](#getstringchars)
  - [ReleaseStringChars](#releasestringchars)
  - [NewStringUTF](#newstringutf)
  - [GetStringUTFLength](#getstringutflength)
  - [GetStringUTFChars](#getstringutfchars)
  - [ReleaseStringUTFChars](#releasestringutfchars)
  - [GetStringRegion](#getstringregion)
  - [GetStringUTFRegion](#getstringutfregion)
  - [GetStringCritical, ReleaseStringCritical](#getstringcritical-releasestringcritical)
- [数组操作](#array-operations)
  - [GetArrayLength](#getarraylength)
  - [NewObjectArray](#newobjectarray)
  - [GetObjectArrayElement](#getobjectarrayelement)
  - [SetObjectArrayElement](#setobjectarrayelement)
  - [New<PrimitiveType>Array 系列例程](#newprimitivetypearray-routines)
  - [Get<PrimitiveType>ArrayElements 系列例程](#getprimitivetypearrayelements-routines)
  - [Release<PrimitiveType>ArrayElements 系列例程](#releaseprimitivearrayelements-routines)
  - [Get<PrimitiveType>ArrayRegion 系列例程](#getprimitivetypearrayregion-routines)
  - [Set<PrimitiveType>ArrayRegion 系列例程](#setprimitivetypearrayregion-routines)
  - [GetPrimitiveArrayCritical, ReleasePrimitiveArrayCritical](#getprimitivearraycritical-releaseprimitivearraycritical)
- [注册本地方法](#registering-native-methods)
  - [RegisterNatives](#registernatives)
  - [UnregisterNatives](#unregisternatives)
- [监视器操作](#monitor-operations)
  - [MonitorEnter](#monitorenter)
  - [MonitorExit](#monitorexit)
- [NIO 支持](#nio-support)
  - [NewDirectByteBuffer](#newdirectbytebuffer)
  - [GetDirectBufferAddress](#getdirectbufferaddress)
  - [GetDirectBufferCapacity](#getdirectbuffercapacity)
- [反射支持](#reflection-support)
  - [FromReflectedMethod](#fromreflectedmethod)
  - [FromReflectedField](#fromreflectedfield)
  - [ToReflectedMethod](#toreflectedmethod)
  - [ToReflectedField](#toreflectedfield)
- [Java 虚拟机接口](#java-vm-interface)
  - [GetJavaVM](#getjavavm)

## 接口函数表 <a id="interface-function-table"></a>

每个函数都可以通过 *JNIEnv* 参数在一个固定偏移处访问。*JNIEnv* 类型是指向一个结构的指针，该结构存储所有 JNI 函数指针。其定义如下：

```
typedef const struct JNINativeInterface *JNIEnv;
```

虚拟机如下面代码示例所示初始化函数表。注意前三个条目是为将来与 COM 兼容而保留的。此外，我们在函数表开头附近预留了若干额外的 `NULL` 条目，以便将来，例如，可以在 FindClass 之后添加一个与类相关的 JNI 操作，而不是加在函数表末尾。

注意函数表可以在所有 JNI 接口指针之间共享。

```
const struct JNINativeInterface ... = {

    NULL,
    NULL,
    NULL,
    NULL,
    GetVersion,

    DefineClass,
    FindClass,

    FromReflectedMethod,
    FromReflectedField,
    ToReflectedMethod,

    GetSuperclass,
    IsAssignableFrom,

    ToReflectedField,

    Throw,
    ThrowNew,
    ExceptionOccurred,
    ExceptionDescribe,
    ExceptionClear,
    FatalError,

    PushLocalFrame,
    PopLocalFrame,

    NewGlobalRef,
    DeleteGlobalRef,
    DeleteLocalRef,
    IsSameObject,
    NewLocalRef,
    EnsureLocalCapacity,

    AllocObject,
    NewObject,
    NewObjectV,
    NewObjectA,

    GetObjectClass,
    IsInstanceOf,

    GetMethodID,

    CallObjectMethod,
    CallObjectMethodV,
    CallObjectMethodA,
    CallBooleanMethod,
    CallBooleanMethodV,
    CallBooleanMethodA,
    CallByteMethod,
    CallByteMethodV,
    CallByteMethodA,
    CallCharMethod,
    CallCharMethodV,
    CallCharMethodA,
    CallShortMethod,
    CallShortMethodV,
    CallShortMethodA,
    CallIntMethod,
    CallIntMethodV,
    CallIntMethodA,
    CallLongMethod,
    CallLongMethodV,
    CallLongMethodA,
    CallFloatMethod,
    CallFloatMethodV,
    CallFloatMethodA,
    CallDoubleMethod,
    CallDoubleMethodV,
    CallDoubleMethodA,
    CallVoidMethod,
    CallVoidMethodV,
    CallVoidMethodA,

    CallNonvirtualObjectMethod,
    CallNonvirtualObjectMethodV,
    CallNonvirtualObjectMethodA,
    CallNonvirtualBooleanMethod,
    CallNonvirtualBooleanMethodV,
    CallNonvirtualBooleanMethodA,
    CallNonvirtualByteMethod,
    CallNonvirtualByteMethodV,
    CallNonvirtualByteMethodA,
    CallNonvirtualCharMethod,
    CallNonvirtualCharMethodV,
    CallNonvirtualCharMethodA,
    CallNonvirtualShortMethod,
    CallNonvirtualShortMethodV,
    CallNonvirtualShortMethodA,
    CallNonvirtualIntMethod,
    CallNonvirtualIntMethodV,
    CallNonvirtualIntMethodA,
    CallNonvirtualLongMethod,
    CallNonvirtualLongMethodV,
    CallNonvirtualLongMethodA,
    CallNonvirtualFloatMethod,
    CallNonvirtualFloatMethodV,
    CallNonvirtualFloatMethodA,
    CallNonvirtualDoubleMethod,
    CallNonvirtualDoubleMethodV,
    CallNonvirtualDoubleMethodA,
    CallNonvirtualVoidMethod,
    CallNonvirtualVoidMethodV,
    CallNonvirtualVoidMethodA,

    GetFieldID,

    GetObjectField,
    GetBooleanField,
    GetByteField,
    GetCharField,
    GetShortField,
    GetIntField,
    GetLongField,
    GetFloatField,
    GetDoubleField,
    SetObjectField,
    SetBooleanField,
    SetByteField,
    SetCharField,
    SetShortField,
    SetIntField,
    SetLongField,
    SetFloatField,
    SetDoubleField,

    GetStaticMethodID,

    CallStaticObjectMethod,
    CallStaticObjectMethodV,
    CallStaticObjectMethodA,
    CallStaticBooleanMethod,
    CallStaticBooleanMethodV,
    CallStaticBooleanMethodA,
    CallStaticByteMethod,
    CallStaticByteMethodV,
    CallStaticByteMethodA,
    CallStaticCharMethod,
    CallStaticCharMethodV,
    CallStaticCharMethodA,
    CallStaticShortMethod,
    CallStaticShortMethodV,
    CallStaticShortMethodA,
    CallStaticIntMethod,
    CallStaticIntMethodV,
    CallStaticIntMethodA,
    CallStaticLongMethod,
    CallStaticLongMethodV,
    CallStaticLongMethodA,
    CallStaticFloatMethod,
    CallStaticFloatMethodV,
    CallStaticFloatMethodA,
    CallStaticDoubleMethod,
    CallStaticDoubleMethodV,
    CallStaticDoubleMethodA,
    CallStaticVoidMethod,
    CallStaticVoidMethodV,
    CallStaticVoidMethodA,

    GetStaticFieldID,

    GetStaticObjectField,
    GetStaticBooleanField,
    GetStaticByteField,
    GetStaticCharField,
    GetStaticShortField,
    GetStaticIntField,
    GetStaticLongField,
    GetStaticFloatField,
    GetStaticDoubleField,

    SetStaticObjectField,
    SetStaticBooleanField,
    SetStaticByteField,
    SetStaticCharField,
    SetStaticShortField,
    SetStaticIntField,
    SetStaticLongField,
    SetStaticFloatField,
    SetStaticDoubleField,

    NewString,

    GetStringLength,
    GetStringChars,
    ReleaseStringChars,

    NewStringUTF,
    GetStringUTFLength,
    GetStringUTFChars,
    ReleaseStringUTFChars,

    GetArrayLength,

    NewObjectArray,
    GetObjectArrayElement,
    SetObjectArrayElement,

    NewBooleanArray,
    NewByteArray,
    NewCharArray,
    NewShortArray,
    NewIntArray,
    NewLongArray,
    NewFloatArray,
    NewDoubleArray,

    GetBooleanArrayElements,
    GetByteArrayElements,
    GetCharArrayElements,
    GetShortArrayElements,
    GetIntArrayElements,
    GetLongArrayElements,
    GetFloatArrayElements,
    GetDoubleArrayElements,

    ReleaseBooleanArrayElements,
    ReleaseByteArrayElements,
    ReleaseCharArrayElements,
    ReleaseShortArrayElements,
    ReleaseIntArrayElements,
    ReleaseLongArrayElements,
    ReleaseFloatArrayElements,
    ReleaseDoubleArrayElements,

    GetBooleanArrayRegion,
    GetByteArrayRegion,
    GetCharArrayRegion,
    GetShortArrayRegion,
    GetIntArrayRegion,
    GetLongArrayRegion,
    GetFloatArrayRegion,
    GetDoubleArrayRegion,
    SetBooleanArrayRegion,
    SetByteArrayRegion,
    SetCharArrayRegion,
    SetShortArrayRegion,
    SetIntArrayRegion,
    SetLongArrayRegion,
    SetFloatArrayRegion,
    SetDoubleArrayRegion,

    RegisterNatives,
    UnregisterNatives,

    MonitorEnter,
    MonitorExit,

    GetJavaVM,

    GetStringRegion,
    GetStringUTFRegion,

    GetPrimitiveArrayCritical,
    ReleasePrimitiveArrayCritical,

    GetStringCritical,
    ReleaseStringCritical,

    NewWeakGlobalRef,
    DeleteWeakGlobalRef,

    ExceptionCheck,

    NewDirectByteBuffer,
    GetDirectBufferAddress,
    GetDirectBufferCapacity,

    GetObjectRefType,

    GetModule
  };
```

## 常量 <a id="constants"></a>

JNI API 中通用若干常量。

### 布尔值 <a id="boolean-values"></a>

```
#define JNI_FALSE 0
#define JNI_TRUE 1
```

### 返回码 <a id="return-codes"></a>

JNI 函数的通用返回值常量。

```
#define JNI_OK           0                 /* success */
#define JNI_ERR          (-1)              /* unknown error */
#define JNI_EDETACHED    (-2)              /* thread detached from the VM */
#define JNI_EVERSION     (-3)              /* JNI version error */
#define JNI_ENOMEM       (-4)              /* not enough memory */
#define JNI_EEXIST       (-5)              /* VM already created */
#define JNI_EINVAL       (-6)              /* invalid arguments */
```

## 版本信息 <a id="version-information"></a>

### GetVersion <a id="getversion"></a>

`jint GetVersion(JNIEnv *env);`

返回本地方法接口的版本。对于 Java SE 平台 10 及更高版本，它返回 `JNI_VERSION_10`。下表给出每个 Java SE 平台发行版所包含的 JNI 版本（对于更早版本的 JNI，使用 JDK 发行版而非 Java SE 平台）：

| Java SE 平台 | JNI 版本 |
| --- | --- |
| 1.1 | `JNI_VERSION_1_1` |
| 1.2 | `JNI_VERSION_1_2` |
| 1.3 | `JNI_VERSION_1_2` |
| 1.4 | `JNI_VERSION_1_4` |
| 5.0 | `JNI_VERSION_1_4` |
| 6 | `JNI_VERSION_1_6` |
| 7 | `JNI_VERSION_1_6` |
| 8 | `JNI_VERSION_1_8` |
| 9 | `JNI_VERSION_9` |
| 10+ | `JNI_VERSION_10` |

链接（LINKAGE）：

在 JNIEnv 接口函数表中的索引 4。

参数（PARAMETERS）：

`env`：JNI 接口指针，不得为 `NULL`。

返回值（RETURNS）：

高 16 位返回主版本号，低 16 位返回次版本号。

### 版本常量 <a id="version-constants"></a>

```
#define JNI_VERSION_1_1 0x00010001
#define JNI_VERSION_1_2 0x00010002
#define JNI_VERSION_1_4 0x00010004
#define JNI_VERSION_1_6 0x00010006
#define JNI_VERSION_1_8 0x00010008
#define JNI_VERSION_9   0x00090000
#define JNI_VERSION_10  0x000a0000
```

## 类操作 <a id="class-operations"></a>

### DefineClass <a id="defineclass"></a>

`jclass DefineClass(JNIEnv *env, const char *name, jobject loader, const jbyte *buf, jsize bufLen);`

从一段原始类数据的缓冲区加载类。DefineClass 调用返回后，虚拟机不再引用包含原始类数据的缓冲区，如有需要该缓冲区可以被丢弃。

链接：

在 JNIEnv 接口函数表中的索引 5。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`name`：要定义的类或接口的名称。字符串以修改版 UTF-8 编码。该值可以为 `NULL`，或者必须与类文件数据中所编码的名称一致。

`loader`：分配给所定义类的类加载器。该值可以为 `NULL`，表示*"null 类加载器"*（或*"引导类加载器"*）。

`buf`：包含 `.class` 文件数据的缓冲区。`NULL` 值将导致 `ClassFormatError`。

`bufLen`：缓冲区长度。

返回值：

返回一个 Java 类对象，或在出错时返回 `NULL`。

抛出：

`ClassFormatError`：如果类数据未指定合法的类。

`ClassCircularityError`：如果某个类或接口会变成自身的超类或超接口。

`OutOfMemoryError`：如果系统内存耗尽。

`SecurityException`：如果调用方试图在 "java" 包树中定义类。

### FindClass <a id="findclass"></a>

`jclass FindClass(JNIEnv *env, const char *name);`

在 JDK 1.1 发行版中，该函数加载一个本地定义的类。它在 `CLASSPATH` 环境变量所指定的目录和 zip 文件中搜索指定名称的类。

自 JDK 1.2 起，Java 安全模型允许非系统类加载并调用本地方法。`FindClass` 定位与当前本地方法关联的类加载器；即声明该本地方法的类的类加载器。如果本地方法属于系统类，则不涉及任何类加载器。否则，将调用适当的类加载器来加载、链接并初始化指定的类。

自 JDK 1.2 起，当通过调用接口调用 `FindClass` 时，没有当前本地方法或其关联的类加载器。在这种情况下，使用 `ClassLoader.getSystemClassLoader` 的结果。这是虚拟机为应用程序创建的类加载器，能够定位 `java.class.path` 属性中列出的类。

如果从库生命周期函数钩子调用 `FindClass`，则类加载器确定如下：

- 对于 `JNI_OnLoad` 和 `JNI_OnLoad_L`，使用加载该本地库的类的类加载器
- 对于 `JNI_OnUnload` 和 `JNI_OnUnload_L`，使用 `ClassLoader.getSystemClassLoader` 返回的类加载器（因为加载时使用的类加载器可能已不存在）

`name` 参数是一个全限定类名或数组类型签名。例如，`java.lang.String` 类的全限定类名为：

```
    "java/lang/String"
```

数组类 `java.lang.Object[]` 的数组类型签名为：

```
    "[Ljava/lang/Object;"
```

链接：

在 JNIEnv 接口函数表中的索引 6。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`name`：全限定类名（即以 "`/`" 分隔的包名，后跟类名）。如果名称以 "`[`"（数组签名字符）开头，则返回数组类。字符串以修改版 UTF-8 编码。`NULL` 值可能导致 `NoClassDefFoundError` 或崩溃。

返回值：

从全限定名返回一个类对象，或如果找不到该类则返回 `NULL`。

抛出：

`ClassFormatError`：如果类数据未指定合法的类。

`ClassCircularityError`：如果某个类或接口会变成自身的超类或超接口。

`NoClassDefFoundError`：如果找不到所请求的类或接口的定义。

`OutOfMemoryError`：如果系统内存耗尽。

### GetSuperclass <a id="getsuperclass"></a>

`jclass GetSuperclass(JNIEnv *env, jclass clazz);`

如果 `clazz` 表示 `Object` 类以外的任何类，则此函数返回表示由 `clazz` 指定的类的超类的对象。

如果 `clazz` 指定 `Object` 类，或者 `clazz` 表示一个接口，则此函数返回 `NULL`。

链接：

在 JNIEnv 接口函数表中的索引 10。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

返回值：

返回由 `clazz` 表示的类的超类，或 `NULL`。

### IsAssignableFrom <a id="isassignablefrom"></a>

`jboolean IsAssignableFrom(JNIEnv *env, jclass clazz1, jclass clazz2);`

确定 `clazz1` 的对象能否安全地强制转换为 `clazz2`。

链接：

在 JNIEnv 接口函数表中的索引 11。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz1`：第一个类参数，不得为 `NULL`。

`clazz2`：第二个类参数，不得为 `NULL`。

返回值：

如果以下任一条件为真，则返回 `JNI_TRUE`：

- 第一个和第二个类参数引用同一个 Java 类。
- 第一个类是第二个类的子类。
- 第一个类以第二个类作为其接口之一。

## 模块操作 <a id="module-operations"></a>

### GetModule <a id="getmodule"></a>

`jobject GetModule(JNIEnv *env, jclass clazz);`

返回该类所在模块的 `java.lang.Module` 对象。如果该类不在命名模块中，则返回该类所属类加载器的未命名模块。如果该类表示数组类型，则此函数返回其元素类型的 `Module` 对象。如果该类表示基本类型或 `void`，则返回 `java.base` 模块的 `Module` 对象。

链接：

在 JNIEnv 接口函数表中的索引 233。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

返回值：

返回该类或接口所属的模块。

起始版本：

JDK/JRE 9

## 异常 <a id="exceptions"></a>

### Throw <a id="throw"></a>

`jint Throw(JNIEnv *env, jthrowable obj);`

导致抛出一个 `java.lang.Throwable` 对象。

链接：

在 JNIEnv 接口函数表中的索引 13。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个 `java.lang.Throwable` 对象，不得为 `NULL`。

返回值：

成功返回 0；失败返回负值。

抛出：

`java.lang.Throwable` 对象 `obj`。

### ThrowNew <a id="thrownew"></a>

`jint ThrowNew(JNIEnv *env, jclass clazz, const char *message);`

用 `message` 指定的消息，从指定类构造一个异常对象，并导致抛出该异常。

链接：

在 JNIEnv 接口函数表中的索引 14。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：`java.lang.Throwable` 的一个子类，不得为 `NULL`。

`message`：用于构造 `java.lang.Throwable` 对象的消息。字符串以修改版 UTF-8 编码。该值可以为 `NULL`。

返回值：

成功返回 0；失败返回负值。

抛出：

新构造的 `java.lang.Throwable` 对象。

### ExceptionOccurred <a id="exceptionoccurred"></a>

`jthrowable ExceptionOccurred(JNIEnv *env);`

确定是否有异常正在被抛出。该异常会一直处于被抛出状态，直到本地代码调用 `ExceptionClear()`，或 Java 代码处理该异常。

链接：

在 JNIEnv 接口函数表中的索引 15。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

返回值：

返回当前正在被抛出的异常对象，或如果当前没有异常被抛出则返回 `NULL`。

### ExceptionDescribe <a id="exceptiondescribe"></a>

`void ExceptionDescribe(JNIEnv *env);`

把异常和栈的回溯信息打印到系统错误报告通道，例如 `stderr`。调用此函数会作为副作用清除未决异常。这是一个为调试提供的便利例程。

链接：

在 JNIEnv 接口函数表中的索引 16。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

### ExceptionClear <a id="exceptionclear"></a>

`void ExceptionClear(JNIEnv *env);`

清除当前正在抛出的任何异常。如果当前没有异常被抛出，此例程无效果。

链接：

在 JNIEnv 接口函数表中的索引 17。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

### FatalError <a id="fatalerror"></a>

`void FatalError(JNIEnv *env, const char *msg);`

引发一个致命错误，并不期望虚拟机恢复。此函数不返回。

链接：

在 JNIEnv 接口函数表中的索引 18。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`msg`：错误消息。字符串以修改版 UTF-8 编码。可以为 `NULL` 值。

### ExceptionCheck <a id="exceptioncheck"></a>

我们引入一个便利函数，用于检查未决异常，而不创建指向异常对象的局部引用。

`jboolean ExceptionCheck(JNIEnv *env);`

当存在未决异常时返回 `JNI_TRUE`；否则返回 `JNI_FALSE`。

链接：

在 JNIEnv 接口函数表中的索引 228。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

## 全局引用与局部引用 <a id="global-and-local-references"></a>

### 全局引用 <a id="global-references"></a>

### NewGlobalRef <a id="newglobalref"></a>

`jobject NewGlobalRef(JNIEnv *env, jobject obj);`

创建指向 `obj` 参数所引用对象的新全局引用。`obj` 参数可以是全局引用或局部引用。全局引用必须通过调用 `DeleteGlobalRef()` 显式释放。

链接：

在 JNIEnv 接口函数表中的索引 21。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个全局或局部引用。可以为 `NULL` 值，此时该函数将返回 `NULL`。

返回值：

返回指向给定 `obj` 的全局引用。

在以下情况下可能返回 `NULL`：

- `obj` 引用 `null`
- 系统内存耗尽
- `obj` 是一个弱全局引用且已被垃圾收集

### DeleteGlobalRef <a id="deleteglobalref"></a>

`void DeleteGlobalRef(JNIEnv *env, jobject globalRef);`

删除 `globalRef` 指向的全局引用。

链接：

在 JNIEnv 接口函数表中的索引 22。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`globalRef`：一个全局引用。可以为 `NULL` 值，此时该函数不执行任何操作。

### 局部引用 <a id="local-references"></a>

局部引用在本地方法调用期间有效。它们在本地方法返回后自动释放。每个局部引用都会消耗一定数量的 Java 虚拟机资源。程序员需要确保本地方法不会过度分配局部引用。尽管局部引用在本地方法返回 Java 后会自动释放，但过度分配局部引用可能导致虚拟机在本地方法执行期间内存耗尽。

### DeleteLocalRef <a id="deletelocalref"></a>

`void DeleteLocalRef(JNIEnv *env, jobject localRef);`

删除 `localRef` 指向的局部引用。

链接：

在 JNIEnv 接口函数表中的索引 23。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`localRef`：一个局部引用。此处传入 `NULL` 值时该函数不执行任何操作。

**注意**：JDK/JRE 1.1 提供了上面的 `DeleteLocalRef` 函数，以便程序员可以手动删除局部引用。例如，如果本地代码遍历一个可能很大的对象数组，并在每次迭代中使用一个元素，那么在下一次迭代创建新的局部引用之前，删除对不再使用的数组元素的局部引用是一种好做法。自 JDK/JRE 1.2 起，又提供了一组用于局部引用生命周期管理的函数。它们是下面列出的四个函数。

### EnsureLocalCapacity <a id="ensurelocalcapacity"></a>

`jint EnsureLocalCapacity(JNIEnv *env, jint capacity);`

确保当前线程中*至少*可以创建给定数量的局部引用。成功返回 0；否则返回负数并抛出一个 `OutOfMemoryError`。

在进入本地方法之前，虚拟机会自动确保至少可以创建 **16** 个局部引用。

为向后兼容，虚拟机在确保的容量之外仍会分配局部引用。（作为调试支持，虚拟机可能向用户给出警告，提示正在创建过多的局部引用。在 JDK 中，程序员可以提供 `-verbose:jni` 命令行选项来开启这些消息。）如果超出确保的容量后无法再创建更多局部引用，虚拟机将调用 `FatalError`。

某些 Java 虚拟机实现可能选择限制最大 `capacity`，这可能导致函数返回错误（例如 `JNI_ERR` 或 `JNI_EINVAL`）。例如，HotSpot JVM 实现使用 `-XX:+MaxJNILocalCapacity` 标志（默认值：65536）。

链接：

在 JNIEnv 接口函数表中的索引 26。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`capacity`：所需局部引用的最小数量。必须 >= 0。

返回值：

成功时为 `JNI_OK`。

起始版本：

JDK/JRE 1.2

### PushLocalFrame <a id="pushlocalframe"></a>

`jint PushLocalFrame(JNIEnv *env, jint capacity);`

创建一个新的局部引用帧，其中至少可以创建给定数量的局部引用。成功返回 0，失败时返回负数并产生一个未决的 `OutOfMemoryError`。

注意，在之前的局部帧中已经创建的局部引用，在当前局部帧中仍然有效。

与 `EnsureLocalCapacity` 一样，某些 Java 虚拟机实现可能选择限制最大 `capacity`，这可能导致函数返回错误。

链接：

在 JNIEnv 接口函数表中的索引 19。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`capacity`：所需局部引用的最小数量。必须 > 0。

返回值：

成功时为 `JNI_OK`。

起始版本：

JDK/JRE 1.2

### PopLocalFrame <a id="poplocalframe"></a>

`jobject PopLocalFrame(JNIEnv *env, jobject result);`

弹出当前局部引用帧，释放所有局部引用，并返回前一个局部引用帧中指向给定 `result` 对象的局部引用。

如果不需要返回指向前一个帧的引用，请把 `NULL` 作为 `result` 传入。

链接：

在 JNIEnv 接口函数表中的索引 20。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`result`：要传递到前一个局部引用帧的对象，可以为 `NULL`。

返回值：

返回前一个局部引用帧中指向给定 `result` 对象的局部引用，或如果给定的 `result` 对象为 `NULL` 则返回 `NULL`。

起始版本：

JDK/JRE 1.2

### NewLocalRef <a id="newlocalref"></a>

`jobject NewLocalRef(JNIEnv *env, jobject ref);`

创建一个新的局部引用，它与 `ref` 引用同一个对象。给定的 `ref` 可以是全局引用、局部引用或 `NULL`。如果 `ref` 引用 `null`，则返回 `NULL`。

链接：

在 JNIEnv 接口函数表中的索引 25。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`ref`：该函数为其创建新局部引用的对象引用。可以为 `NULL` 值。

返回值：

返回一个新的局部引用，它与 `ref` 引用同一个对象。

在以下情况下可能返回 `NULL`：

- `ref` 引用 `null`
- 系统内存耗尽
- `ref` 是一个弱全局引用且已被垃圾收集

起始版本：

JDK/JRE 1.2

## 弱全局引用 <a id="weak-global-references"></a>

弱全局引用是一种特殊的全局引用。与普通全局引用不同，弱全局引用允许底层 Java 对象被垃圾收集。任何使用全局引用或局部引用的场合都可以使用弱全局引用。

弱全局引用与 Java 虚引用（`java.lang.ref.PhantomReference`）有关。在确定对象是否*虚可达*（phantom reachable，见 `java.lang.ref`）时，对特定对象的弱全局引用被视为指向该对象的虚引用。这样的弱全局引用会在指向同一对象的 `PhantomReference` 被垃圾收集器清除的同一时刻，变得在功能上等同于 `NULL`。

由于垃圾收集可能在本地方法运行期间发生，被弱全局引用引用的对象可能随时被释放。尽管弱全局引用*可以*用在全局引用所用的场合，但通常并不合适，因为它们可能在没有通知的情况下变得在功能上等同于 `NULL`。

`IsSameObject` 可用于把弱全局引用与非 `NULL` 的局部或全局引用进行比较。如果对象相同，只要另一个引用未被删除，该弱全局引用就不会变得在功能上等同于 `NULL`。

`IsSameObject` 还可用于把弱全局引用与 `NULL` 比较，以确定底层对象是否已被释放。然而，程序员不应依赖这种检查来确定弱全局引用在将来任何 JNI 函数调用中是否可（作为非 `NULL` 引用）使用，因为期间的一次垃圾收集可能会改变该弱全局引用。

相反，建议使用 `NewLocalRef` 或 `NewGlobalRef` 之一来获取指向底层对象的（强）局部引用或全局引用。如果对象已被释放，这些函数将返回 `NULL`。否则，新引用将阻止底层对象被释放。如果新引用非 `NULL`，就可以用它来访问底层对象，并在不再需要该访问时删除它。

### NewWeakGlobalRef <a id="newweakglobalref"></a>

`jweak NewWeakGlobalRef(JNIEnv *env, jobject obj);`

创建一个新的弱全局引用。该弱全局引用不会阻止给定对象被垃圾收集。`IsSameObject` 可用于测试该引用所指向的对象是否已被释放。如果 `obj` 引用 `null`，或 `obj` 是一个弱全局引用，或虚拟机内存耗尽，则返回 `NULL`。如果虚拟机内存耗尽，将抛出一个 `OutOfMemoryError`。

链接：

在 JNIEnv 接口函数表中的索引 226。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：要为其创建全局弱引用的对象。

返回值：

返回指向给定 `obj` 的全局弱引用。

在以下情况下可能返回 `NULL`：

- `obj` 引用 `null`
- 系统内存耗尽
- `obj` 是一个弱全局引用且已被垃圾收集

抛出：

如果系统内存耗尽，抛出 `OutOfMemoryError`。

起始版本：

JDK/JRE 1.2

### DeleteWeakGlobalRef <a id="deleteweakglobalref"></a>

`void DeleteWeakGlobalRef(JNIEnv *env, jweak obj);`

删除给定弱全局引用所需的虚拟机资源。

链接：

在 JNIEnv 接口函数表中的索引 227。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：要删除的全局弱引用。如果传入 `NULL`，此函数不执行任何操作。

起始版本：

JDK/JRE 1.2

## 对象操作 <a id="object-operations"></a>

### AllocObject <a id="allocobject"></a>

`jobject AllocObject(JNIEnv *env, jclass clazz);`

分配一个新的 Java 对象，**而不调用该对象的任何构造函数**。返回指向该对象的引用。

**注意**：Java 语言规范"实现终结（Finalization）"（[JLS §12.6.1](http://docs.oracle.com/javase/specs/jls/se17/html/jls-12.html#jls-12.6.1)）指出："对象 o 在其构造函数调用了 o 的 Object 构造函数且该调用成功完成之前，是不可终结的"。由于 AllocObject() 不调用构造函数，用此函数创建的对象不符合终结条件。

clazz 参数不得引用数组类。

链接：

在 JNIEnv 接口函数表中的索引 27。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象的引用，不得为 `NULL`。

返回值：

返回一个 Java 对象，或如果该对象无法被构造则返回 `NULL`。

抛出：

`InstantiationException`：如果该类是接口或抽象类。

`OutOfMemoryError`：如果系统内存耗尽。

### NewObject, NewObjectA, NewObjectV <a id="newobject-newobjecta-newobjectv"></a>

`jobject NewObject(JNIEnv *env, jclass clazz, jmethodID methodID, ...);`

`jobject NewObjectA(JNIEnv *env, jclass clazz, jmethodID methodID, const jvalue *args);`

`jobject NewObjectV(JNIEnv *env, jclass clazz, jmethodID methodID, va_list args);`

构造一个新的 Java 对象。方法 ID 指示要调用哪个构造函数方法。该 ID 必须通过调用 `GetMethodID()` 获得，方法名为 `<init>`，返回类型为 `void`（`V`）。

`clazz` 参数不得引用数组类。

NewObject

程序员把要传递给构造函数的所有参数紧跟在 `methodID` 参数之后放置。`NewObject()` 接受这些参数，并把它们传递给程序员希望调用的 Java 方法。

链接：

在 JNIEnv 接口函数表中的索引 28。

NewObjectA

程序员把要传递给构造函数的所有参数放在紧跟在 `methodID` 参数之后的 `jvalue` 数组 `args` 中。`NewObjectA()` 接受该数组中的参数，并进而把它们传递给程序员希望调用的 Java 方法。

链接：

在 JNIEnv 接口函数表中的索引 30。

NewObjectV

程序员把要传递给构造函数的所有参数放在紧跟在 `methodID` 参数之后的 `va_list` 类型参数 `args` 中。`NewObjectV()` 接受这些参数，并进而把它们传递给程序员希望调用的 Java 方法。

链接：

在 JNIEnv 接口函数表中的索引 29。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象的引用，不得为 `NULL`。

`methodID`：构造函数的方法 ID。

NewObject 的附加参数：

传递给构造函数的参数。

NewObjectA 的附加参数：

`args`：传递给构造函数的参数数组。

NewObjectV 的附加参数：

`args`：传递给构造函数的参数的 `va_list`。

返回值：

返回一个 Java 对象，或如果该对象无法被构造则返回 `NULL`。

抛出：

`InstantiationException`：如果该类是接口或抽象类。

`OutOfMemoryError`：如果系统内存耗尽。

构造函数抛出的任何异常。

### GetObjectClass <a id="getobjectclass"></a>

`jclass GetObjectClass(JNIEnv *env, jobject obj);`

返回一个对象的类。

链接：

在 JNIEnv 接口函数表中的索引 31。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个 Java 对象，不得为 `NULL`。

返回值：

返回一个 Java 类对象。

### GetObjectRefType <a id="getobjectreftype"></a>

`jobjectRefType GetObjectRefType(JNIEnv* env, jobject obj);`

返回 `obj` 参数所引用对象的类型。参数 `obj` 可以是局部引用、全局引用、弱全局引用或 `NULL`。

链接：

在 JNIEnv 接口函数表中的索引 232。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个局部、全局或弱全局引用。

返回值：

`GetObjectRefType` 函数返回以下定义为 `jobjectRefType` 的枚举值之一：

```
JNIInvalidRefType    = 0
JNILocalRefType      = 1
JNIGlobalRefType     = 2
JNIWeakGlobalRefType = 3
```

如果参数 `obj` 是弱全局引用类型，则返回 `JNIWeakGlobalRefType`。

如果参数 `obj` 是全局引用类型，则返回 `JNIGlobalRefType`。

如果参数 `obj` 是局部引用类型，则返回 `JNILocalRefType`。

如果参数 `obj` 不是合法引用，则此函数的返回值为 `JNIInvalidRefType`。

无效引用是指不是合法句柄的引用。也就是说，`obj` 指针地址并不指向从某个引用创建函数分配的内存位置，或从 JNI 函数返回的内存位置。

因此，`NULL` 是一个无效引用，`GetObjectRefType(env,NULL)` 将返回 `JNIInvalidRefType`。

另一方面，空引用（null reference），即指向 null 的引用，将返回该空引用最初被创建时的引用类型。

`GetObjectRefType` 不能用于已删除的引用。

由于引用通常实现为指向内存数据结构的指针，这些内存可能被虚拟机中任何引用分配服务重新使用，因此一旦删除，`GetObjectRefType` 会返回什么值是不确定的。

起始版本：

JDK/JRE 1.6

### IsInstanceOf <a id="isinstanceof"></a>

`jboolean IsInstanceOf(JNIEnv *env, jobject obj, jclass clazz);`

测试一个对象是否为一个类的实例。

链接：

在 JNIEnv 接口函数表中的索引 32。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个 Java 对象，可能为 `NULL` 值。

`clazz`：一个 Java 类对象，不得为 `NULL`。

返回值：

如果 `obj` 能强制转换为 `clazz`，则返回 `JNI_TRUE`；否则返回 `JNI_FALSE`。`NULL` 对象可以强制转换为任何类。

### IsSameObject <a id="issameobject"></a>

`jboolean IsSameObject(JNIEnv *env, jobject ref1, jobject ref2);`

测试两个引用是否指向同一个 Java 对象。

链接：

在 JNIEnv 接口函数表中的索引 24。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`ref1`：一个 Java 对象，可以为 `NULL`。

`ref2`：一个 Java 对象，可以为 `NULL`。

返回值：

如果 `ref1` 和 `ref2` 指向同一个 Java 对象，或两者都为 `NULL`，则返回 `JNI_TRUE`；否则返回 `JNI_FALSE`。

## 访问对象的字段 <a id="accessing-fields-of-objects"></a>

### GetFieldID <a id="getfieldid"></a>

`jfieldID GetFieldID(JNIEnv *env, jclass clazz, const char *name, const char *sig);`

返回类的实例（非静态）字段的字段 ID。该字段由其名称和签名指定。*Get<type>Field* 和 *Set<type>Field* 系列访问器函数使用字段 ID 来获取对象字段。

`GetFieldID()` 会使未初始化的类被初始化。

`GetFieldID()` 不能用于获取数组的 length 字段。请改用 `GetArrayLength()`。

链接：

在 JNIEnv 接口函数表中的索引 94。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`name`：以 0 结尾的修改版 UTF-8 字符串形式的字段名，不得为 `NULL`。

`sig`：以 0 结尾的修改版 UTF-8 字符串形式的字段签名，不得为 `NULL`。

返回值：

返回一个字段 ID，或如果操作失败则返回 `NULL`。

抛出：

`NoSuchFieldError`：如果找不到指定的字段。

`ExceptionInInitializerError`：如果类初始化器因异常而失败。

`OutOfMemoryError`：如果系统内存耗尽。

### Get<type>Field 系列例程 <a id="gettypefield-routines"></a>

*NativeType* *Get<type>Field*`(JNIEnv *env, jobject obj, jfieldID fieldID);`

该系列访问器例程返回对象的实例（非静态）字段的值。要访问的字段由通过调用 `GetFieldID()` 获得的字段 ID 指定。

下表描述了 *Get<type>Field* 例程名称和结果类型。你应当把 *Get<type>Field* 中的 *type* 替换为字段的 Java 类型，或使用表中某个实际的例程名称，并把 *NativeType* 替换为该例程对应的本地类型。

| *Get<type>Field* 例程名称 | 本地类型 |
| --- | --- |
| `GetObjectField()` | jobject |
| `GetBooleanField()` | jboolean |
| `GetByteField()` | jbyte |
| `GetCharField()` | jchar |
| `GetShortField()` | jshort |
| `GetIntField()` | jint |
| `GetLongField()` | jlong |
| `GetFloatField()` | jfloat |
| `GetDoubleField()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引：

| *Get<type>Field* 例程名称 | 索引 |
| --- | --- |
| `GetObjectField()` | 95 |
| `GetBooleanField()` | 96 |
| `GetByteField()` | 97 |
| `GetCharField()` | 98 |
| `GetShortField()` | 99 |
| `GetIntField()` | 100 |
| `GetLongField()` | 101 |
| `GetFloatField()` | 102 |
| `GetDoubleField()` | 103 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个 Java 对象，不得为 `NULL`。

`fieldID`：一个合法的字段 ID。

返回值：

返回字段的内容。

### Set<type>Field 系列例程 <a id="settypefield-routines"></a>

`void` *Set<type>Field*`(JNIEnv *env, jobject obj, jfieldID fieldID,` *NativeType* `value);`

该系列访问器例程设置对象的实例（非静态）字段的值。要访问的字段由通过调用 `GetFieldID()` 获得的字段 ID 指定。

下表描述了 *Set<type>Field* 例程名称和值类型。你应当把 *Set<type>Field* 中的 *type* 替换为字段的 Java 类型，或使用表中某个实际的例程名称，并把 *NativeType* 替换为该例程对应的本地类型。

| *Set<type>Field* 例程 | 本地类型 |
| --- | --- |
| `SetObjectField()` | jobject |
| `SetBooleanField()` | jboolean |
| `SetByteField()` | jbyte |
| `SetCharField()` | jchar |
| `SetShortField()` | jshort |
| `SetIntField()` | jint |
| `SetLongField()` | jlong |
| `SetFloatField()` | jfloat |
| `SetDoubleField()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *Set<type>Field* 例程 | 索引 |
| --- | --- |
| `SetObjectField()` | 104 |
| `SetBooleanField()` | 105 |
| `SetByteField()` | 106 |
| `SetCharField()` | 107 |
| `SetShortField()` | 108 |
| `SetIntField()` | 109 |
| `SetLongField()` | 110 |
| `SetFloatField()` | 111 |
| `SetDoubleField()` | 112 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个 Java 对象，不得为 `NULL`。

`fieldID`：一个合法的字段 ID。

`value`：字段的新值。

## 调用实例方法 <a id="calling-instance-methods"></a>

从本地代码调用方法时，务必注意这些方法是否可能是[调用方敏感的](2026/jni-guide-zh/02-设计概览.md#calling-caller-sensitive-methods)。

### GetMethodID <a id="getmethodid"></a>

`jmethodID GetMethodID(JNIEnv *env, jclass clazz, const char *name, const char *sig);`

返回类或接口的实例（非静态）方法的方法 ID。该方法可能定义在 `clazz` 的某个超类型中并由 `clazz` 继承。该方法由其名称和签名确定。

`GetMethodID()` 会使未初始化的类被初始化。

要获取构造函数的方法 ID，请提供 `<init>` 作为方法名，`void`（`V`）作为返回类型。

链接：

在 JNIEnv 接口函数表中的索引 33。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`name`：以 0 结尾的修改版 UTF-8 字符串形式的方法名，不得为 `NULL`。

`sig`：以 0 结尾的修改版 UTF-8 字符串形式的方法签名，不得为 `NULL`。

返回值：

返回一个方法 ID，或如果找不到指定的方法则返回 `NULL`。

抛出：

`NoSuchMethodError`：如果找不到指定的方法。

`ExceptionInInitializerError`：如果类初始化器因异常而失败。

`OutOfMemoryError`：如果系统内存耗尽。

### Call<type>Method 系列例程、Call<type>MethodA 系列例程、Call<type>MethodV 系列例程 <a id="calltypemethod-routines-calltypemethoda-routines-calltypemethodv-routines"></a>

*NativeType* *Call<type>Method*`(JNIEnv *env, jobject obj, jmethodID methodID, ...);`

*NativeType* *Call<type>MethodA*`(JNIEnv *env, jobject obj, jmethodID methodID, const jvalue *args);`

*NativeType* *Call<type>MethodV*`(JNIEnv *env, jobject obj, jmethodID methodID, va_list args);`

这三个系列操作中的方法用于从本地方法调用 Java 实例方法。它们仅在向所调用方法传递参数的机制上有所不同。

这些系列操作根据指定的方法 ID 在 Java 对象上调用一个实例（非静态）方法。`methodID` 参数必须通过调用 `GetMethodID()` 获得。

当这些函数用于调用私有方法和构造函数时，方法 ID 必须派生自 `obj` 的真实类，而不是其某个超类。

Call<type>Method 系列例程

程序员把要传递给该方法的所有参数紧跟在 `methodID` 参数之后放置。*Call<type>Method* 例程接受这些参数，并把它们传递给程序员希望调用的 Java 方法。

Call<type>MethodA 系列例程

程序员把该方法的所有参数放在紧跟在 `methodID` 参数之后的 `jvalue` 数组 `args` 中。*Call<type>MethodA* 例程接受该数组中的参数，并进而把它们传递给程序员希望调用的 Java 方法。

Call<type>MethodV 系列例程

程序员把该方法的所有参数放在紧跟在 `methodID` 参数之后的 `va_list` 类型参数 `args` 中。*Call<type>MethodV* 例程接受这些参数，并进而把它们传递给程序员希望调用的 Java 方法。

下表根据结果类型描述各个方法调用例程。你应当把 *Call<type>Method* 中的 *type* 替换为所调用方法的 Java 类型（或使用表中某个实际的方法调用例程名称），并把 *NativeType* 替换为该例程对应的本地类型。

| *Call<type>Method* 例程名称 | 本地类型 |
| --- | --- |
| `CallVoidMethod()` `CallVoidMethodA()` `CallVoidMethodV()` | void |
| `CallObjectMethod()` `CallObjectMethodA()` `CallObjectMethodV()` | jobject |
| `CallBooleanMethod()` `CallBooleanMethodA()` `CallBooleanMethodV()` | jboolean |
| `CallByteMethod()` `CallByteMethodA()` `CallByteMethodV()` | jbyte |
| `CallCharMethod()` `CallCharMethodA()` `CallCharMethodV()` | jchar |
| `CallShortMethod()` `CallShortMethodA()` `CallShortMethodV()` | jshort |
| `CallIntMethod()` `CallIntMethodA()` `CallIntMethodV()` | jint |
| `CallLongMethod()` `CallLongMethodA()` `CallLongMethodV()` | jlong |
| `CallFloatMethod()` `CallFloatMethodA()` `CallFloatMethodV()` | jfloat |
| `CallDoubleMethod()` `CallDoubleMethodA()` `CallDoubleMethodV()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引：

| *Call<type>Method* 例程名称 | 索引 |
| --- | --- |
| `CallVoidMethod()` `CallVoidMethodA()` `CallVoidMethodV()` | 61 63 62 |
| `CallObjectMethod()` `CallObjectMethodA()` `CallObjectMethodV()` | 34 36 35 |
| `CallBooleanMethod()` `CallBooleanMethodA()` `CallBooleanMethodV()` | 37 39 38 |
| `CallByteMethod()` `CallByteMethodA()` `CallByteMethodV()` | 40 42 41 |
| `CallCharMethod()` `CallCharMethodA()` `CallCharMethodV()` | 43 45 44 |
| `CallShortMethod()` `CallShortMethodA()` `CallShortMethodV()` | 46 48 47 |
| `CallIntMethod()` `CallIntMethodA()` `CallIntMethodV()` | 49 51 50 |
| `CallLongMethod()` `CallLongMethodA()` `CallLongMethodV()` | 52 54 53 |
| `CallFloatMethod()` `CallFloatMethodA()` `CallFloatMethodV()` | 55 57 56 |
| `CallDoubleMethod()` `CallDoubleMethodA()` `CallDoubleMethodV()` | 58 60 59 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个 Java 对象，不得为 `NULL`。

`methodID`：一个合法的方法 ID。

Call<type>Method 系列例程的附加参数：

传递给 Java 方法的参数。

Call<type>MethodA 系列例程的附加参数：

`args`：参数数组。

Call<type>MethodV 系列例程的附加参数：

`args`：参数的 `va_list`。

返回值：

返回调用 Java 方法的结果。

抛出：

Java 方法执行期间抛出的异常。

### CallNonvirtual<type>Method 系列例程、CallNonvirtual<type>MethodA 系列例程、CallNonvirtual<type>MethodV 系列例程 <a id="callnonvirtualtypemethod-routines-callnonvirtualtypemethoda-routines-callnonvirtualtypemethodv-routines"></a>

*NativeType* *CallNonvirtual<type>Method*`(JNIEnv *env, jobject obj, jclass clazz, jmethodID methodID, ...);`

*NativeType* *CallNonvirtual<type>MethodA*`(JNIEnv *env, jobject obj, jclass clazz, jmethodID methodID, const jvalue *args);`

*NativeType* *CallNonvirtual<type>MethodV*`(JNIEnv *env, jobject obj, jclass clazz, jmethodID methodID, va_list args);`

这些系列操作根据指定的类和方法 ID，在 Java 对象上调用一个实例（非静态）方法。`methodID` 参数必须通过对类 `clazz` 调用 `GetMethodID()` 获得。

*CallNonvirtual<type>Method* 系列例程与 *Call<type>Method* 系列例程不同。*Call<type>Method* 例程根据对象的类或接口来调用方法，而 *CallNonvirtual<type>Method* 例程根据由 `clazz` 参数指定的类（从中获取方法 ID）来调用方法。方法 ID 必须从该对象的真实类或其某个超类型获取。

*CallNonvirtual<type>Method* 例程是调用 Java 8 引入的*"默认接口方法"*的机制。

CallNonvirtual<type>Method 系列例程

程序员把要传递给该方法的所有参数紧跟在 `methodID` 参数之后放置。*CallNonvirtual<type>Method* 例程接受这些参数，并把它们传递给程序员希望调用的 Java 方法。

CallNonvirtual<type>MethodA 系列例程

程序员把该方法的所有参数放在紧跟在 `methodID` 参数之后的 `jvalue` 数组 `args` 中。*CallNonvirtual<type>MethodA* 例程接受该数组中的参数，并进而把它们传递给程序员希望调用的 Java 方法。

CallNonvirtual<type>MethodV 系列例程

程序员把该方法的所有参数放在紧跟在 `methodID` 参数之后的 `va_list` 类型参数 `args` 中。*CallNonvirtualMethodV* 例程接受这些参数，并进而把它们传递给程序员希望调用的 Java 方法。

下表根据结果类型描述各个方法调用例程。你应当把 *CallNonvirtual<type>Method* 中的 *type* 替换为该方法的 Java 类型，或使用表中某个实际的方法调用例程名称，并把 *NativeType* 替换为该例程对应的本地类型。

| *CallNonvirtual<type>Method* 例程名称 | 本地类型 |
| --- | --- |
| `CallNonvirtualVoidMethod()` `CallNonvirtualVoidMethodA()` `CallNonvirtualVoidMethodV()` | void |
| `CallNonvirtualObjectMethod()` `CallNonvirtualObjectMethodA()` `CallNonvirtualObjectMethodV()` | jobject |
| `CallNonvirtualBooleanMethod()` `CallNonvirtualBooleanMethodA()` `CallNonvirtualBooleanMethodV()` | jboolean |
| `CallNonvirtualByteMethod()` `CallNonvirtualByteMethodA()` `CallNonvirtualByteMethodV()` | jbyte |
| `CallNonvirtualCharMethod()` `CallNonvirtualCharMethodA()` `CallNonvirtualCharMethodV()` | jchar |
| `CallNonvirtualShortMethod()` `CallNonvirtualShortMethodA()` `CallNonvirtualShortMethodV()` | jshort |
| `CallNonvirtualIntMethod()` `CallNonvirtualIntMethodA()` `CallNonvirtualIntMethodV()` | jint |
| `CallNonvirtualLongMethod()` `CallNonvirtualLongMethodA()` `CallNonvirtualLongMethodV()` | jlong |
| `CallNonvirtualFloatMethod()` `CallNonvirtualFloatMethodA()` `CallNonvirtualFloatMethodV()` | jfloat |
| `CallNonvirtualDoubleMethod()` `CallNonvirtualDoubleMethodA()` `CallNonvirtualDoubleMethodV()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *CallNonvirtual<type>Method* 例程名称 | 索引 |
| --- | --- |
| `CallNonvirtualVoidMethod()` `CallNonvirtualVoidMethodA()` `CallNonvirtualVoidMethodV()` | 91 93 92 |
| `CallNonvirtualObjectMethod()` `CallNonvirtualObjectMethodA()` `CallNonvirtualObjectMethodV()` | 64 66 65 |
| `CallNonvirtualBooleanMethod()` `CallNonvirtualBooleanMethodA()` `CallNonvirtualBooleanMethodV()` | 67 69 68 |
| `CallNonvirtualByteMethod()` `CallNonvirtualByteMethodA()` `CallNonvirtualByteMethodV()` | 70 72 71 |
| `CallNonvirtualCharMethod()` `CallNonvirtualCharMethodA()` `CallNonvirtualCharMethodV()` | 73 75 74 |
| `CallNonvirtualShortMethod()` `CallNonvirtualShortMethodA()` `CallNonvirtualShortMethodV()` | 76 78 77 |
| `CallNonvirtualIntMethod()` `CallNonvirtualIntMethodA()` `CallNonvirtualIntMethodV()` | 79 81 80 |
| `CallNonvirtualLongMethod()` `CallNonvirtualLongMethodA()` `CallNonvirtualLongMethodV()` | 82 84 83 |
| `CallNonvirtualFloatMethod()` `CallNonvirtualFloatMethodA()` `CallNonvirtualFloatMethodV()` | 85 87 86 |
| `CallNonvirtualDoubleMethod()` `CallNonvirtualDoubleMethodA()` `CallNonvirtualDoubleMethodV()` | 88 90 89 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类，不得为 `NULL`。

`obj`：一个 Java 对象，不得为 `NULL`。

`methodID`：一个方法 ID。

CallNonvirtual<type>Method 系列例程的附加参数：

传递给 Java 方法的参数。

CallNonvirtual<type>MethodA 系列例程的附加参数：

`args`：参数数组。

CallNonvirtual<type>MethodV 系列例程的附加参数：

`args`：参数的 `va_list`。

返回值：

返回调用 Java 方法的结果。

抛出：

Java 方法执行期间抛出的异常。

## 访问静态字段 <a id="accessing-static-fields"></a>

### GetStaticFieldID <a id="getstaticfieldid"></a>

`jfieldID GetStaticFieldID(JNIEnv *env, jclass clazz, const char *name, const char *sig);`

返回类的静态字段的字段 ID。该字段由其名称和签名指定。*GetStatic<type>Field* 和 *SetStatic<type>Field* 系列访问器函数使用字段 ID 来获取静态字段。

`GetStaticFieldID()` 会使未初始化的类被初始化。

链接：

在 JNIEnv 接口函数表中的索引 144。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`name`：以 0 结尾的修改版 UTF-8 字符串形式的静态字段名，不得为 `NULL`。

`sig`：以 0 结尾的修改版 UTF-8 字符串形式的字段签名，不得为 `NULL`。

返回值：

返回一个字段 ID，或如果找不到指定的静态字段则返回 `NULL`。

抛出：

`NoSuchFieldError`：如果找不到指定的静态字段。

`ExceptionInInitializerError`：如果类初始化器因异常而失败。

`OutOfMemoryError`：如果系统内存耗尽。

### GetStatic<type>Field 系列例程 <a id="getstatictypefield-routines"></a>

*NativeType* *GetStatic<type>Field*`(JNIEnv *env, jclass clazz, jfieldID fieldID);`

该系列访问器例程返回对象的静态字段的值。要访问的字段由字段 ID 指定，该 ID 通过调用 `GetStaticFieldID()` 获得。

下表描述了该系列 get 例程的名称和结果类型。你应当把 *GetStatic<type>Field* 中的 *type* 替换为字段的 Java 类型，或表中某个实际的静态字段访问器例程名称，并把 *NativeType* 替换为该例程对应的本地类型。

| *GetStatic<type>Field* 例程名称 | 本地类型 |
| --- | --- |
| `GetStaticObjectField()` | jobject |
| `GetStaticBooleanField()` | jboolean |
| `GetStaticByteField()` | jbyte |
| `GetStaticCharField()` | jchar |
| `GetStaticShortField()` | jshort |
| `GetStaticIntField()` | jint |
| `GetStaticLongField()` | jlong |
| `GetStaticFloatField()` | jfloat |
| `GetStaticDoubleField()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *GetStatic<type>Field* 例程名称 | 索引 |
| --- | --- |
| `GetStaticObjectField()` | 145 |
| `GetStaticBooleanField()` | 146 |
| `GetStaticByteField()` | 147 |
| `GetStaticCharField()` | 148 |
| `GetStaticShortField()` | 149 |
| `GetStaticIntField()` | 150 |
| `GetStaticLongField()` | 151 |
| `GetStaticFloatField()` | 152 |
| `GetStaticDoubleField()` | 153 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`fieldID`：一个合法的静态字段 ID。

返回值：

返回该静态字段的内容。

### SetStatic<type>Field 系列例程 <a id="setstatictypefield-routines"></a>

`void` *SetStatic<type>Field*`(JNIEnv *env, jclass clazz, jfieldID fieldID,` *NativeType* `value);`

该系列访问器例程设置对象的静态字段的值。要访问的字段由字段 ID 指定，该 ID 通过调用 `GetStaticFieldID()` 获得。

下表描述了 set 例程的名称和值类型。你应当把 *SetStatic<type>Field* 中的 *type* 替换为字段的 Java 类型，或表中某个实际的静态字段 set 例程名称，并把 *NativeType* 替换为该例程对应的本地类型。

| *SetStatic<type>Field* 例程名称 | NativeType |
| --- | --- |
| `SetStaticObjectField()` | jobject |
| `SetStaticBooleanField()` | jboolean |
| `SetStaticByteField()` | jbyte |
| `SetStaticCharField()` | jchar |
| `SetStaticShortField()` | jshort |
| `SetStaticIntField()` | jint |
| `SetStaticLongField()` | jlong |
| `SetStaticFloatField()` | jfloat |
| `SetStaticDoubleField()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *SetStatic<type>Field* 例程名称 | 索引 |
| --- | --- |
| `SetStaticObjectField()` | 154 |
| `SetStaticBooleanField()` | 155 |
| `SetStaticByteField()` | 156 |
| `SetStaticCharField()` | 157 |
| `SetStaticShortField()` | 158 |
| `SetStaticIntField()` | 159 |
| `SetStaticLongField()` | 160 |
| `SetStaticFloatField()` | 161 |
| `SetStaticDoubleField()` | 162 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`fieldID`：一个合法的静态字段 ID。

`value`：字段的新值。

## 调用静态方法 <a id="calling-static-methods"></a>

从本地代码调用方法时，务必注意这些方法是否可能是[调用方敏感的](2026/jni-guide-zh/02-设计概览.md#calling-caller-sensitive-methods)。

### GetStaticMethodID <a id="getstaticmethodid"></a>

`jmethodID GetStaticMethodID(JNIEnv *env, jclass clazz, const char *name, const char *sig);`

返回类的静态方法的方法 ID。该方法由其名称和签名指定。

`GetStaticMethodID()` 会使未初始化的类被初始化。

链接：

在 JNIEnv 接口函数表中的索引 113。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`name`：以 0 结尾的修改版 UTF-8 字符串形式的静态方法名，不得为 `NULL`。

`sig`：以 0 结尾的修改版 UTF-8 字符串形式的方法签名，不得为 `NULL`。

返回值：

返回一个方法 ID，或如果操作失败则返回 `NULL`。

抛出：

`NoSuchMethodError`：如果找不到指定的静态方法。

`ExceptionInInitializerError`：如果类初始化器因异常而失败。

`OutOfMemoryError`：如果系统内存耗尽。

### CallStatic<type>Method 系列例程、CallStatic<type>MethodA 系列例程、CallStatic<type>MethodV 系列例程 <a id="callstatictypemethod-routines-callstatictypemethoda-routines-callstatictypemethodv-routines"></a>

*NativeType* *CallStatic<type>Method*`(JNIEnv *env, jclass clazz, jmethodID methodID, ...);`

*NativeType* *CallStatic<type>MethodA*`(JNIEnv *env, jclass clazz, jmethodID methodID, jvalue *args);`

*NativeType* *CallStatic<type>MethodV*`(JNIEnv *env, jclass clazz, jmethodID methodID, va_list args);`

该系列操作根据指定的方法 ID，在 Java 对象上调用一个静态方法。`methodID` 参数必须通过调用 `GetStaticMethodID()` 获得。

方法 ID 必须派生自 `clazz`，而不是其某个超类。

CallStatic<type>Method 系列例程

程序员应当把要传递给该方法的所有参数紧跟在 `methodID` 参数之后放置。*CallStatic<type>Method* 例程接受这些参数，并把它们传递给程序员希望调用的 Java 方法。

CallStatic<type>MethodA 系列例程

程序员应当把该方法的所有参数放在紧跟在 `methodID` 参数之后的 `jvalue` 数组 `args` 中。*CallStaticMethodA* 例程接受该数组中的参数，并进而把它们传递给程序员希望调用的 Java 方法。

CallStatic<type>MethodV 系列例程

程序员应当把该方法的所有参数放在紧跟在 `methodID` 参数之后的 `va_list` 类型参数 `args` 中。*CallStaticMethodV* 例程接受这些参数，并进而把它们传递给程序员希望调用的 Java 方法。

下表根据结果类型描述各个方法调用例程。你应当把 *CallStatic<type>Method* 中的 *type* 替换为该方法的 Java 类型，或表中某个实际的方法调用例程名称，并把 *NativeType* 替换为该例程对应的本地类型。

| *CallStatic<type>Method* 例程名称 | 本地类型 |
| --- | --- |
| `CallStaticVoidMethod()` `CallStaticVoidMethodA()` `CallStaticVoidMethodV()` | void |
| `CallStaticObjectMethod()` `CallStaticObjectMethodA()` `CallStaticObjectMethodV()` | jobject |
| `CallStaticBooleanMethod()` `CallStaticBooleanMethodA()` `CallStaticBooleanMethodV()` | jboolean |
| `CallStaticByteMethod()` `CallStaticByteMethodA()` `CallStaticByteMethodV()` | jbyte |
| `CallStaticCharMethod()` `CallStaticCharMethodA()` `CallStaticCharMethodV()` | jchar |
| `CallStaticShortMethod()` `CallStaticShortMethodA()` `CallStaticShortMethodV()` | jshort |
| `CallStaticIntMethod()` `CallStaticIntMethodA()` `CallStaticIntMethodV()` | jint |
| `CallStaticLongMethod()` `CallStaticLongMethodA()` `CallStaticLongMethodV()` | jlong |
| `CallStaticFloatMethod()` `CallStaticFloatMethodA()` `CallStaticFloatMethodV()` | jfloat |
| `CallStaticDoubleMethod()` `CallStaticDoubleMethodA()` `CallStaticDoubleMethodV()` | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *CallStatic<type>Method* 例程名称 | 索引 |
| --- | --- |
| `CallStaticVoidMethod()` `CallStaticVoidMethodA()` `CallStaticVoidMethodV()` | 141 143 142 |
| `CallStaticObjectMethod()` `CallStaticObjectMethodA()` `CallStaticObjectMethodV()` | 114 116 115 |
| `CallStaticBooleanMethod()` `CallStaticBooleanMethodA()` `CallStaticBooleanMethodV()` | 117 119 118 |
| `CallStaticByteMethod()` `CallStaticByteMethodA()` `CallStaticByteMethodV()` | 120 122 121 |
| `CallStaticCharMethod()` `CallStaticCharMethodA()` `CallStaticCharMethodV()` | 123 125 124 |
| `CallStaticShortMethod()` `CallStaticShortMethodA()` `CallStaticShortMethodV()` | 126 128 127 |
| `CallStaticIntMethod()` `CallStaticIntMethodA()` `CallStaticIntMethodV()` | 129 131 130 |
| `CallStaticLongMethod()` `CallStaticLongMethodA()` `CallStaticLongMethodV()` | 132 134 133 |
| `CallStaticFloatMethod()` `CallStaticFloatMethodA()` `CallStaticFloatMethodV()` | 135 137 136 |
| `CallStaticDoubleMethod()` `CallStaticDoubleMethodA()` `CallStaticDoubleMethodV()` | 138 140 139 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`methodID`：一个合法的静态方法 ID。

CallStatic<type>Method 系列例程的附加参数：

传递给静态方法的参数。

CallStatic<type>MethodA 系列例程的附加参数：

`args`：参数数组。

CallStatic<type>MethodV 系列例程的附加参数：

`args`：参数的 `va_list`。

返回值：

返回调用静态 Java 方法的结果。

抛出：

Java 方法执行期间抛出的异常。

## 字符串操作 <a id="string-operations"></a>

本规范对 JVM 如何在内部表示 Java 字符串不作任何假设。这些操作返回的字符串：

- `GetStringChars()`
- `GetStringUTFChars()`
- `GetStringRegion()`
- `GetStringUTFRegion()`
- `GetStringCritical()`

因此并不要求以 NULL 结尾。程序员应通过 [`GetStringLength()`](#getstringlength) 或 [`GetStringUTFLength()`](#getstringutflength) 确定所需的缓冲区容量。

### NewString <a id="newstring"></a>

`jstring NewString(JNIEnv *env, const jchar *unicodeChars, jsize len);`

从 Unicode 字符数组构造一个新的 `java.lang.String` 对象。

链接：

在 JNIEnv 接口函数表中的索引 163。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`unicodeChars`：指向 Unicode 字符串的指针。可以为 `NULL` 值，此时 `len` 必须为 0。

`len`：Unicode 字符串的长度。可以为 0。

返回值：

返回一个 Java 字符串对象，或如果该字符串无法被构造则返回 `NULL`。

抛出：

`OutOfMemoryError`：如果系统内存耗尽。

### GetStringLength <a id="getstringlength"></a>

`jsize GetStringLength(JNIEnv *env, jstring string);`

返回 Java 字符串的长度（Unicode 字符的数量）。

链接：

在 JNIEnv 接口函数表中的索引 164。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`string`：一个 Java 字符串对象，不得为 `NULL`。

返回值：

返回该 Java 字符串的长度。

### GetStringChars <a id="getstringchars"></a>

`const jchar * GetStringChars(JNIEnv *env, jstring string, jboolean *isCopy);`

返回指向该字符串的 Unicode 字符数组的指针。该指针在调用 `ReleaseStringChars()` 之前一直有效。

如果 `isCopy` 不为 `NULL`，那么如果进行了复制，`*isCopy` 被置为 `JNI_TRUE`；如果未进行复制，则被置为 `JNI_FALSE`。

链接：

在 JNIEnv 接口函数表中的索引 165。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`string`：一个 Java 字符串对象，不得为 `NULL`。

`isCopy`：指向一个布尔值的指针，可以为 `NULL` 值。

返回值：

返回指向 Unicode 字符串的指针，或如果操作失败则返回 `NULL`。

### ReleaseStringChars <a id="releasestringchars"></a>

`void ReleaseStringChars(JNIEnv *env, jstring string, const jchar *chars);`

通知虚拟机本地代码不再需要访问 `chars`。`chars` 参数是使用 `GetStringChars()` 从 `string` 获得的指针。

链接：

在 JNIEnv 接口函数表中的索引 166。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`string`：一个 Java 字符串对象，不得为 `NULL`。

`chars`：指向 Unicode 字符串的指针，为先前由 `GetStringChars()` 返回的指针。

### NewStringUTF <a id="newstringutf"></a>

`jstring NewStringUTF(JNIEnv *env, const char *bytes);`

从修改版 UTF-8 编码的字符数组构造一个新的 `java.lang.String` 对象。

链接：

在 JNIEnv 接口函数表中的索引 167。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`bytes`：指向修改版 UTF-8 字符串的指针，不得为 `NULL`。

返回值：

返回一个 Java 字符串对象，或如果该字符串无法被构造则返回 `NULL`。

抛出：

`OutOfMemoryError`：如果系统内存耗尽。

### GetStringUTFLength <a id="getstringutflength"></a>

`jsize GetStringUTFLength(JNIEnv *env, jstring string);`

返回字符串的修改版 UTF-8 表示的长度（以字节计）。

链接：

在 JNIEnv 接口函数表中的索引 168。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`string`：一个 Java 字符串对象，不得为 `NULL`。

返回值：

返回该字符串的 UTF-8 长度。

### GetStringUTFChars <a id="getstringutfchars"></a>

`const char * GetStringUTFChars(JNIEnv *env, jstring string, jboolean *isCopy);`

返回指向以修改版 UTF-8 编码表示该字符串的字节数组的指针。该数组在通过 `ReleaseStringUTFChars()` 释放之前一直有效。

如果 `isCopy` 不为 `NULL`，那么如果进行了复制，`*isCopy` 被置为 `JNI_TRUE`；如果未进行复制，则被置为 `JNI_FALSE`。

链接：

在 JNIEnv 接口函数表中的索引 169。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`string`：一个 Java 字符串对象，不得为 `NULL`。

`isCopy`：指向一个布尔值的指针，可以为 `NULL` 值。

返回值：

返回指向修改版 UTF-8 字符串的指针，或如果操作失败则返回 `NULL`。

### ReleaseStringUTFChars <a id="releasestringutfchars"></a>

`void ReleaseStringUTFChars(JNIEnv *env, jstring string, const char *utf);`

通知虚拟机本地代码不再需要访问 `utf`。`utf` 参数是使用 `GetStringUTFChars()` 从 `string` 派生的指针。

链接：

在 JNIEnv 接口函数表中的索引 170。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`string`：一个 Java 字符串对象，不得为 `NULL`。

`utf`：指向修改版 UTF-8 字符串的指针，为先前由 `GetStringUTFChars()` 返回的指针。

**注意**：在 JDK/JRE 1.1 中，程序员可以在用户提供的缓冲区中获取基本类型数组元素。自 JDK/JRE 1.2 起，提供了额外的函数集，允许本地代码在用户提供的缓冲区中获取 Unicode（UTF-16）或修改版 UTF-8 编码的字符。参见下面的函数。

### GetStringRegion <a id="getstringregion"></a>

`void GetStringRegion(JNIEnv *env, jstring str, jsize start, jsize len, jchar *buf);`

把从偏移 `start` 开始的 `len` 个 Unicode 字符复制到给定缓冲区 `buf` 中。

链接：

在 JNIEnv 接口函数表中的索引 220。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`str`：一个 Java 字符串对象，不得为 `NULL`。

`start`：要复制的字符串中第一个 Unicode 字符的索引。必须大于或等于零，并小于字符串长度（"`GetStringLength()`"）。

`len`：要复制的 Unicode 字符数量。必须大于或等于零，且 "`start + len`" 必须小于字符串长度（"`GetStringLength()`"）。

`buf`：要复制字符串区域到的 Unicode 字符缓冲区。如果给定 `len` > 0，则不得为 `NULL`。

抛出：

`StringIndexOutOfBoundsException`：索引溢出时。

起始版本：

JDK/JRE 1.2

### GetStringUTFRegion <a id="getstringutfregion"></a>

`void GetStringUTFRegion(JNIEnv *env, jstring str, jsize start, jsize len, char *buf);`

把从偏移 `start` 开始的 `len` 个 Unicode 字符转换为修改版 UTF-8 编码，并把结果放入给定缓冲区 `buf` 中。

`len` 参数指定*Unicode 字符*的数量。结果产生的修改版 UTF-8 编码字符数可能大于给定的 `len` 参数。可使用 `GetStringUTFLength()` 来确定所需字符缓冲区的最大大小。

由于本规范不要求结果字符串副本以 NULL 结尾，建议在调用此函数之前清空给定字符缓冲区（例如 "`memset()`"），以便安全地执行 `strlen()`。

链接：

在 JNIEnv 接口函数表中的索引 221。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`str`：一个 Java 字符串对象，不得为 `NULL`。

`start`：要复制的字符串中第一个 Unicode 字符的索引。必须大于或等于零，并小于字符串长度。

`len`：要复制的 Unicode 字符数量。必须大于零，且 "`start + len`" 必须小于字符串长度（"`GetStringLength()`"）。

`buf`：要复制字符串区域到的 Unicode 字符缓冲区。如果给定 `len` > 0，则不得为 `NULL`。

抛出：

`StringIndexOutOfBoundsException`：索引溢出时。

起始版本：

JDK/JRE 1.2

### GetStringCritical, ReleaseStringCritical <a id="getstringcritical-releasestringcritical"></a>

`const jchar * GetStringCritical(JNIEnv *env, jstring string, jboolean *isCopy);`

`void ReleaseStringCritical(JNIEnv *env, jstring string, const jchar *carray);`

这两个函数的语义与现有的 `Get/ReleaseStringChars` 函数相似。如果可能，虚拟机返回指向字符串元素的指针；否则进行复制。**然而，这些函数的使用方式有重大限制。** 在由 `Get/ReleaseStringCritical` 调用包围的代码段中，本地代码不得发出任意 JNI 调用，也不得导致当前线程阻塞。

`Get/ReleaseStringCritical` 的限制与 `Get/ReleasePrimitiveArrayCritical` 的限制类似。

链接（GetStringCritical）：

在 JNIEnv 接口函数表中的索引 224。

链接（ReleaseStringCritical）：

在 JNIEnv 接口函数表中的索引 225。

参见：

[GetStringChars](#getstringchars)

[ReleaseStringChars](#releasestringchars)

起始版本：

JDK/JRE 1.2

## 数组操作 <a id="array-operations"></a>

### GetArrayLength <a id="getarraylength"></a>

`jsize GetArrayLength(JNIEnv *env, jarray array);`

返回数组中元素的数量。

链接：

在 JNIEnv 接口函数表中的索引 171。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组对象，不得为 `NULL`。

返回值：

返回该数组的长度。

### NewObjectArray <a id="newobjectarray"></a>

`jobjectArray NewObjectArray(JNIEnv *env, jsize length, jclass elementClass, jobject initialElement);`

构造一个新的数组，用于存放类 `elementClass` 的对象。所有元素初始都设置为 `initialElement`。

链接：

在 JNIEnv 接口函数表中的索引 172。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`length`：数组大小，必须 >= 0。

`elementClass`：数组元素类，不得为 `NULL`。

`initialElement`：初始化值，可以为 `NULL` 值。

返回值：

返回一个 Java 数组对象，或如果该数组无法被构造则返回 `NULL`。

抛出：

`OutOfMemoryError`：如果系统内存耗尽。

### GetObjectArrayElement <a id="getobjectarrayelement"></a>

`jobject GetObjectArrayElement(JNIEnv *env, jobjectArray array, jsize index);`

返回 `Object` 数组的一个元素。

链接：

在 JNIEnv 接口函数表中的索引 173。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组，不得为 `NULL`。

`index`：数组索引，必须 >= 0 且小于数组长度（"`GetArrayLength()`"）。

返回值：

返回一个 Java 对象。

抛出：

`ArrayIndexOutOfBoundsException`：如果 `index` 未指定数组中的合法索引。

### SetObjectArrayElement <a id="setobjectarrayelement"></a>

`void SetObjectArrayElement(JNIEnv *env, jobjectArray array, jsize index, jobject value);`

设置 `Object` 数组的一个元素。

链接：

在 JNIEnv 接口函数表中的索引 174。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组，不得为 `NULL`。

`index`：数组索引，必须 >= 0 且小于数组长度（"`GetArrayLength()`"）。

`value`：新值，可以为 `NULL` 值。

抛出：

`ArrayIndexOutOfBoundsException`：如果 `index` 未指定数组中的合法索引。

`ArrayStoreException`：如果 `value` 的类不是数组元素类的子类。

### New<PrimitiveType>Array 系列例程 <a id="newprimitivetypearray-routines"></a>

*ArrayType* *New<PrimitiveType>Array*`(JNIEnv *env, jsize length);`

该系列操作用于构造一个新的基本类型数组对象。下表描述了具体的基本类型数组构造函数。你应当把 *New<PrimitiveType>Array* 替换为表中某个实际的基本类型数组构造函数例程名称，并把 ArrayType 替换为该例程对应的数组类型。

| *New<PrimitiveType>Array* 系列例程 | 数组类型 |
| --- | --- |
| `NewBooleanArray()` | jbooleanArray |
| `NewByteArray()` | jbyteArray |
| `NewCharArray()` | jcharArray |
| `NewShortArray()` | jshortArray |
| `NewIntArray()` | jintArray |
| `NewLongArray()` | jlongArray |
| `NewFloatArray()` | jfloatArray |
| `NewDoubleArray()` | jdoubleArray |

链接：

在 JNIEnv 接口函数表中的索引。

| *New<PrimitiveType>Array* 系列例程 | 索引 |
| --- | --- |
| `NewBooleanArray()` | 175 |
| `NewByteArray()` | 176 |
| `NewCharArray()` | 177 |
| `NewShortArray()` | 178 |
| `NewIntArray()` | 179 |
| `NewLongArray()` | 180 |
| `NewFloatArray()` | 181 |
| `NewDoubleArray()` | 182 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`length`：数组长度，必须 >= 0。

返回值：

返回一个 Java 数组，或如果该数组无法被构造则返回 `NULL`。

抛出：

`OutOfMemoryError`：如果系统内存耗尽。

### Get<PrimitiveType>ArrayElements 系列例程 <a id="getprimitivetypearrayelements-routines"></a>

*NativeType* `*`*Get<PrimitiveType>ArrayElements*`(JNIEnv *env,` *ArrayType* `array, jboolean *isCopy);`

该系列函数返回基本类型数组的主体。结果在调用相应的 *Release<PrimitiveType>ArrayElements()* 函数之前一直有效。**由于返回的数组可能是 Java 数组的副本，对返回数组的修改在调用 *Release<PrimitiveType>ArrayElements()* 之前不一定会反映在原始数组中。**

如果 `isCopy` 不为 `NULL`，那么如果进行了复制，`*isCopy` 被置为 `JNI_TRUE`；如果未进行复制，则被置为 `JNI_FALSE`。

下表描述了具体的基本类型数组元素访问器。你应当进行以下替换：

- 把 *Get<PrimitiveType>ArrayElements* 替换为下表中某个实际的基本类型元素访问器例程名称。
- 把 *ArrayType* 替换为对应的数组类型。
- 把 *NativeType* 替换为该例程对应的本地类型。

无论布尔数组在 Java 虚拟机中如何表示，`GetBooleanArrayElements()` 总是返回指向 `jboolean` 的指针，每个字节表示一个元素（非紧凑表示）。所有其他类型的数组都保证在内存中连续。

| *Get<PrimitiveType>ArrayElements* 系列例程 | 数组类型 | 本地类型 |
| --- | --- | --- |
| `GetBooleanArrayElements()` | jbooleanArray | jboolean |
| `GetByteArrayElements()` | jbyteArray | jbyte |
| `GetCharArrayElements()` | jcharArray | jchar |
| `GetShortArrayElements()` | jshortArray | jshort |
| `GetIntArrayElements()` | jintArray | jint |
| `GetLongArrayElements()` | jlongArray | jlong |
| `GetFloatArrayElements()` | jfloatArray | jfloat |
| `GetDoubleArrayElements()` | jdoubleArray | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *Get<PrimitiveType>ArrayElements* 系列例程 | 索引 |
| --- | --- |
| `GetBooleanArrayElements()` | 183 |
| `GetByteArrayElements()` | 184 |
| `GetCharArrayElements()` | 185 |
| `GetShortArrayElements()` | 186 |
| `GetIntArrayElements()` | 187 |
| `GetLongArrayElements()` | 188 |
| `GetFloatArrayElements()` | 189 |
| `GetDoubleArrayElements()` | 190 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组对象，不得为 `NULL`。

`isCopy`：指向一个布尔值的指针，可以为 `NULL` 值。

返回值：

返回指向数组元素的指针，或如果操作失败则返回 `NULL`。

抛出：

`OutOfMemoryError`：如果系统内存耗尽。

### Release<PrimitiveType>ArrayElements 系列例程 <a id="releaseprimitivearrayelements-routines"></a>

`void` *Release<PrimitiveType>ArrayElements*`(JNIEnv *env,` *ArrayType* `array,` *NativeType* `*elems, jint mode);`

该系列函数通知虚拟机本地代码不再需要访问 `elems`。`elems` 参数是使用相应的 *Get<PrimitiveType>ArrayElements()* 函数从 `array` 派生的指针。如有必要，此函数把对 `elems` 所做的所有修改复制回原始数组。

`mode` 参数提供关于应如何释放数组缓冲区的信息。如果 `elems` 不是 `array` 中元素的副本，则 `mode` 无效果。否则，`mode` 具有如下表所示的影响：

<a id="ReleaseMode"></a>基本类型数组释放模式

| mode | 操作 |
| --- | --- |
| `0` | 复制回内容并释放 `elems` 缓冲区 |
| `JNI_COMMIT` | 复制回内容但不释放 `elems` 缓冲区 |
| `JNI_ABORT` | 释放缓冲区而不复制回可能的修改 |

在大多数情况下，程序员把 "0" 作为 `mode` 参数传入，以确保固定数组和复制数组的行为一致。其他选项让程序员对内存管理有更多控制，应极其谨慎地使用。如果当 `elems` 是 `array` 中元素的副本时把 `JNI_COMMIT` 作为 `mode` 参数传入，那么应再作一次最终调用 *Release<PrimitiveType>ArrayElements*，传入 `mode` 参数为 "0" 或 `JNI_ABORT`，以释放 `elems` 缓冲区。

下表描述了组成该基本类型数组释放器系列的具体例程。你应当进行以下替换：

- 把 *Release<PrimitiveType>ArrayElements* 替换为下表中某个实际的基本类型数组释放器例程名称。
- 把 *ArrayType* 替换为对应的数组类型。
- 把 *NativeType* 替换为该例程对应的本地类型。

| *Release<PrimitiveType>ArrayElements* 系列例程 | 数组类型 | 本地类型 |
| --- | --- | --- |
| `ReleaseBooleanArrayElements()` | jbooleanArray | jboolean |
| `ReleaseByteArrayElements()` | jbyteArray | jbyte |
| `ReleaseCharArrayElements()` | jcharArray | jchar |
| `ReleaseShortArrayElements()` | jshortArray | jshort |
| `ReleaseIntArrayElements()` | jintArray | jint |
| `ReleaseLongArrayElements()` | jlongArray | jlong |
| `ReleaseFloatArrayElements()` | jfloatArray | jfloat |
| `ReleaseDoubleArrayElements()` | jdoubleArray | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *Release<PrimitiveType>ArrayElements* 系列例程 | 索引 |
| --- | --- |
| `ReleaseBooleanArrayElements()` | 191 |
| `ReleaseByteArrayElements()` | 192 |
| `ReleaseCharArrayElements()` | 193 |
| `ReleaseShortArrayElements()` | 194 |
| `ReleaseIntArrayElements()` | 195 |
| `ReleaseLongArrayElements()` | 196 |
| `ReleaseFloatArrayElements()` | 197 |
| `ReleaseDoubleArrayElements()` | 198 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组对象，不得为 `NULL`。

`elems`：指向数组元素的指针，为先前 *Get<PrimitiveType>ArrayElements* 调用返回的指针。

`mode`：释放模式：`0`、`JNI_COMMIT` 或 `JNI_ABORT`。

### Get<PrimitiveType>ArrayRegion 系列例程 <a id="getprimitivetypearrayregion-routines"></a>

`void` *Get<PrimitiveType>ArrayRegion*`(JNIEnv *env,` *ArrayType* `array, jsize start, jsize len,` *NativeType* `*buf);`

该系列函数把一个基本类型数组的区域复制到缓冲区中。

下表描述了具体的基本类型数组元素访问器。你应当进行以下替换：

- 把 *Get<PrimitiveType>ArrayRegion* 替换为下表中某个实际的基本类型元素访问器例程名称。
- 把 *ArrayType* 替换为对应的数组类型。
- 把 *NativeType* 替换为该例程对应的本地类型。

| *Get<PrimitiveType>ArrayRegion* 例程 | 数组类型 | 本地类型 |
| --- | --- | --- |
| `GetBooleanArrayRegion()` | jbooleanArray | jboolean |
| `GetByteArrayRegion()` | jbyteArray | jbyte |
| `GetCharArrayRegion()` | jcharArray | jchar |
| `GetShortArrayRegion()` | jshortArray | jshort |
| `GetIntArrayRegion()` | jintArray | jint |
| `GetLongArrayRegion()` | jlongArray | jlong |
| `GetFloatArrayRegion()` | jfloatArray | jfloat |
| `GetDoubleArrayRegion()` | jdoubleArray | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *Get<PrimitiveType>ArrayRegion* 例程 | 索引 |
| --- | --- |
| `GetBooleanArrayRegion()` | 199 |
| `GetByteArrayRegion()` | 200 |
| `GetCharArrayRegion()` | 201 |
| `GetShortArrayRegion()` | 202 |
| `GetIntArrayRegion()` | 203 |
| `GetLongArrayRegion()` | 204 |
| `GetFloatArrayRegion()` | 205 |
| `GetDoubleArrayRegion()` | 206 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组，不得为 `NULL`。

`start`：起始索引，必须大于或等于零，并小于数组长度（`GetArrayLength()`）。

`len`：要复制的元素数量，必须大于或等于零，且 "`start + len`" 必须小于数组长度（"`GetArrayLength()`"）。

`buf`：目标缓冲区，不得为 `NULL`。

抛出：

`ArrayIndexOutOfBoundsException`：如果该区域中的某个索引不合法。

### Set<PrimitiveType>ArrayRegion 系列例程 <a id="setprimitivetypearrayregion-routines"></a>

`void` *Set<PrimitiveType>ArrayRegion*`(JNIEnv *env,` *ArrayType* `array, jsize start, jsize len, const` *NativeType* `*buf);`

该系列函数从缓冲区把基本类型数组的一个区域复制回去。

下表描述了具体的基本类型数组元素访问器。你应当进行以下替换：

- 把 *Set<PrimitiveType>ArrayRegion* 替换为下表中某个实际的基本类型元素访问器例程名称。
- 把 *ArrayType* 替换为对应的数组类型。
- 把 *NativeType* 替换为该例程对应的本地类型。

| *Set<PrimitiveType>ArrayRegion* 例程 | 数组类型 | 本地类型 |
| --- | --- | --- |
| `SetBooleanArrayRegion()` | jbooleanArray | jboolean |
| `SetByteArrayRegion()` | jbyteArray | jbyte |
| `SetCharArrayRegion()` | jcharArray | jchar |
| `SetShortArrayRegion()` | jshortArray | jshort |
| `SetIntArrayRegion()` | jintArray | jint |
| `SetLongArrayRegion()` | jlongArray | jlong |
| `SetFloatArrayRegion()` | jfloatArray | jfloat |
| `SetDoubleArrayRegion()` | jdoubleArray | jdouble |

链接：

在 JNIEnv 接口函数表中的索引。

| *Set<PrimitiveType>ArrayRegion* 例程 | 索引 |
| --- | --- |
| `SetBooleanArrayRegion()` | 207 |
| `SetByteArrayRegion()` | 208 |
| `SetCharArrayRegion()` | 209 |
| `SetShortArrayRegion()` | 210 |
| `SetIntArrayRegion()` | 211 |
| `SetLongArrayRegion()` | 212 |
| `SetFloatArrayRegion()` | 213 |
| `SetDoubleArrayRegion()` | 214 |

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组，不得为 `NULL`。

`start`：起始索引，必须大于或等于零，并小于数组长度（`GetArrayLength()`）。

`len`：要复制的元素数量，必须大于或等于零，且 "`start + len`" 必须小于数组长度（"`GetArrayLength()`"）。

`buf`：源缓冲区，不得为 `NULL`。

抛出：

`ArrayIndexOutOfBoundsException`：如果该区域中的某个索引不合法。

**注意**：程序员可使用 *Get/Release<primitivetype>ArrayElements* 函数获取指向基本类型数组元素的指针。如果虚拟机支持固定，则返回指向原始数据的指针；否则进行复制。*Get/Release<primitivetype>ArrayCritical* 函数允许本地代码即使在虚拟机不支持固定的情况下也能获取指向数组元素的直接指针。

### GetPrimitiveArrayCritical, ReleasePrimitiveArrayCritical <a id="getprimitivearraycritical-releaseprimitivearraycritical"></a>

`void * GetPrimitiveArrayCritical(JNIEnv *env, jarray array, jboolean *isCopy);`

`void ReleasePrimitiveArrayCritical(JNIEnv *env, jarray array, void *carray, jint mode);`

这两个函数的语义与现有的 *Get/Release<primitivetype>ArrayElements* 函数非常相似。如果可能，虚拟机返回指向基本类型数组的指针；否则进行复制。**然而，这些函数的使用方式有重大限制。**

在调用 `GetPrimitiveArrayCritical` 之后，本地代码在调用 `ReleasePrimitiveArrayCritical` 之前不应运行过长时间。我们必须把这对函数内部的代码视为在"临界区（critical region）"中运行。在临界区内部，本地代码不得调用其他 JNI 函数，也不得调用任何可能导致当前线程阻塞并等待其他 Java 线程的系统调用。（例如，当前线程不得对正被另一个 Java 线程写入的流调用 `read`。）

**这些限制使本地代码更有可能获得未复制的数组版本，即使虚拟机不支持固定。** 例如，当本地代码持有通过 `GetPrimitiveArrayCritical` 获得的数组指针时，虚拟机可能暂时禁用垃圾收集。

多对 `GetPrimitiveArrayCritical` 和 `ReleasePrimitiveArrayCritical` 可以嵌套。例如：

```
  jint len = (*env)->GetArrayLength(env, arr1);
  jbyte *a1 = (*env)->GetPrimitiveArrayCritical(env, arr1, 0);
  jbyte *a2 = (*env)->GetPrimitiveArrayCritical(env, arr2, 0);
  /* We need to check in case the VM tried to make a copy. */
  if (a1 == NULL || a2 == NULL) {
    ... /* out of memory exception thrown */
  }
  memcpy(a1, a2, len);
  (*env)->ReleasePrimitiveArrayCritical(env, arr2, a2, 0);
  (*env)->ReleasePrimitiveArrayCritical(env, arr1, a1, 0);
```

注意，如果虚拟机在内部以不同格式表示数组，`GetPrimitiveArrayCritical` 仍可能复制数组。因此我们需要检查其返回值是否为 `NULL`，以应对可能的内存不足情况。

GetPrimitiveArrayCritical

链接：

在 JNIEnv 接口函数表中的链接索引 222。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组，不得为 `NULL`。

`isCopy`：指向一个布尔值的指针，可以为 `NULL` 值。

返回值：

返回指向数组元素的指针，或如果操作失败则返回 NULL。

抛出：

`OutOfMemoryError`：如果系统内存耗尽。

起始版本：

JDK/JRE 1.2

ReleasePrimitiveArrayCritical

链接：

在 JNIEnv 接口函数表中的链接索引 223。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`array`：一个 Java 数组，不得为 `NULL`。

`carray`：由 `GetPrimitiveArrayCritical` 返回的临界数组指针。

`mode`：释放模式（见[基本类型数组释放模式](#ReleaseMode)）：`0`、`JNI_COMMIT` 或 `JNI_ABORT`。如果 `carray` 不是副本，则忽略。

起始版本：

JDK/JRE 1.2

## 注册本地方法 <a id="registering-native-methods"></a>

### RegisterNatives <a id="registernatives"></a>

`jint RegisterNatives(JNIEnv *env, jclass clazz, const JNINativeMethod *methods, jint nMethods);`

把本地方法注册到由 `clazz` 参数指定的类。`methods` 参数指定一个 `JNINativeMethod` 结构数组，其中包含本地方法的名称、签名和函数指针。JNINativeMethod 结构的 `name` 和 `signature` 字段是指向修改版 UTF-8 字符串的指针。`nMethods` 参数指定数组中本地方法的数量。`JNINativeMethod` 结构定义如下：

```
typedef struct {
    char *name;
    char *signature;
    void *fnPtr;
} JNINativeMethod;
```

函数指针在名义上必须具有以下签名：

```
ReturnType (*fnPtr)(JNIEnv *env, jobject objectOrClass, ...);
```

请注意，`RegisterNatives` 可以通过更改给定本地 Java 方法所执行的本地代码，来改变 JVM 文档化的行为（包括加密算法、正确性、安全性、类型安全）。因此，使用包含调用 `RegisterNatives` 函数的本地库的应用程序时要谨慎。

链接：

在 JNIEnv 接口函数表中的索引 215。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

`methods`：类中的本地方法，不得为 `NULL`。

`nMethods`：类中本地方法的数量，必须大于零。

返回值：

成功返回 "0"；失败返回负值。

抛出：

`NoSuchMethodError`：如果找不到指定的方法，或该方法不是 native 的。

### UnregisterNatives <a id="unregisternatives"></a>

`jint UnregisterNatives(JNIEnv *env, jclass clazz);`

取消注册类的本地方法。该类回到其通过本地方法函数链接或注册之前的状态。

此函数不应在正常的本地代码中使用。相反，它为特殊程序提供了一种重新加载和重新链接本地库的方式。

链接：

在 JNIEnv 接口函数表中的索引 216。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`clazz`：一个 Java 类对象，不得为 `NULL`。

返回值：

成功返回 "0"；失败返回负值。

## 监视器操作 <a id="monitor-operations"></a>

### MonitorEnter <a id="monitorenter"></a>

`jint MonitorEnter(JNIEnv *env, jobject obj);`

进入与 `obj` 所引用的底层 Java 对象关联的监视器。

进入与 obj 所引用对象关联的监视器。`obj` 引用不得为 `NULL`。

每个 Java 对象都有一个与之关联的监视器。如果当前线程已经拥有与 `obj` 关联的监视器，它会递增监视器中的一个计数器，该计数器指示此线程进入监视器的次数。如果与 `obj` 关联的监视器未被任何线程拥有，则当前线程成为该监视器的所有者，并把该监视器的进入计数设为 1。如果另一个线程已经拥有与 `obj` 关联的监视器，则当前线程等待直到该监视器被释放，然后再次尝试获取所有权。

通过 `MonitorEnter` JNI 函数调用进入的监视器，不能用 `monitorexit` Java 虚拟机指令或同步方法返回来退出。`MonitorEnter` JNI 函数调用和 `monitorenter` Java 虚拟机指令可能竞争进入与同一个对象关联的监视器。

为避免死锁，通过 `MonitorEnter` JNI 函数调用进入的监视器必须用 `MonitorExit` JNI 调用退出，除非使用 `DetachCurrentThread` 调用来隐式释放 JNI 监视器。

链接：

在 JNIEnv 接口函数表中的索引 217。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个普通 Java 对象或类对象，不得为 `NULL`。

返回值：

成功返回 "0"；失败返回负值。

### MonitorExit <a id="monitorexit"></a>

`jint MonitorExit(JNIEnv *env, jobject obj);`

当前线程必须是 `obj` 所引用的底层 Java 对象关联的监视器的所有者。线程递减指示它进入该监视器的次数的计数器。如果计数器值变为零，则当前线程释放该监视器。

本地代码不得使用 `MonitorExit` 来退出通过同步方法或 `monitorenter` Java 虚拟机指令进入的监视器。

链接：

在 JNIEnv 接口函数表中的索引 218。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`obj`：一个普通 Java 对象或类对象，不得为 `NULL`。

返回值：

成功返回 "0"；失败返回负值。

抛出：

`IllegalMonitorStateException`：如果当前线程不拥有该监视器。

## NIO 支持 <a id="nio-support"></a>

与 NIO 相关的入口点允许本地代码访问 `java.nio` 的*直接缓冲区*（direct buffer）。直接缓冲区的内容可能位于普通垃圾收集堆之外的本地内存中。关于直接缓冲区的信息，请参见 [NIO 包中的缓冲区](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/package-summary.html#buffers)以及 [`java.nio.ByteBuffer`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/ByteBuffer.html) 类的规范。

有三个函数允许 JNI 代码创建、检查和操作直接缓冲区：

- [`NewDirectByteBuffer`](#newdirectbytebuffer)
- [`GetDirectBufferAddress`](#getdirectbufferaddress)
- [`GetDirectBufferCapacity`](#getdirectbuffercapacity)

每个 Java 虚拟机实现都必须支持这些函数，但并非每个实现都要求支持对直接缓冲区的 JNI 访问。如果 JVM 不支持这种访问，则 `NewDirectByteBuffer` 和 `GetDirectBufferAddress` 函数必须总是返回 `NULL`，而 `GetDirectBufferCapacity` 函数必须总是返回 `-1`。如果 JVM *确实*支持这种访问，则这三个函数必须被实现为返回适当的值。

### NewDirectByteBuffer <a id="newdirectbytebuffer"></a>

`jobject NewDirectByteBuffer(JNIEnv* env, void* address, jlong capacity);`

分配并返回一个直接 `java.nio.ByteBuffer`，它指向从内存地址 `address` 开始、长度为 `capacity` 字节的内存块。返回缓冲区的字节序总是大端序（高字节在前；`java.nio.ByteOrder.BIG_ENDIAN`）。

调用此函数并把结果字节缓冲区对象返回给 Java 层代码的本地代码，应确保该缓冲区指向一个对读取（以及适当时对写入）可访问的合法内存区域。试图从 Java 代码访问无效内存位置，要么返回任意值，要么没有可见效果，要么导致抛出未指定的异常。

链接：

在 JNIEnv 接口函数表中的索引 229。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`address`：内存区域的起始地址，不得为 `NULL`。

`capacity`：内存区域的大小（以字节计），必须为正数。

返回值：

返回对新实例化的 `java.nio.ByteBuffer` 对象的局部引用。如果发生异常，或此虚拟机不支持对直接缓冲区的 JNI 访问，则返回 `NULL`。

抛出：

`OutOfMemoryError`：如果 `ByteBuffer` 对象的分配失败。

起始版本：

JDK/JRE 1.4

### GetDirectBufferAddress <a id="getdirectbufferaddress"></a>

`void* GetDirectBufferAddress(JNIEnv* env, jobject buf);`

获取并返回给定直接 `java.nio.Buffer` 所引用的内存区域的起始地址。

此函数允许本地代码访问与 Java 代码通过缓冲区对象可访问的相同内存区域。

链接：

在 JNIEnv 接口函数表中的索引 230。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`buf`：一个直接 `java.nio.Buffer` 对象，不得为 `NULL`。

返回值：

返回缓冲区所引用的内存区域的起始地址。如果该内存区域未定义、给定对象不是直接 `java.nio.Buffer`，或此虚拟机不支持对直接缓冲区的 JNI 访问，则返回 `NULL`。

起始版本：

JDK/JRE 1.4

### GetDirectBufferCapacity <a id="getdirectbuffercapacity"></a>

`jlong GetDirectBufferCapacity(JNIEnv* env, jobject buf);`

获取并返回给定直接 `java.nio.Buffer` 所引用的内存区域的容量。容量是该内存区域包含的*元素*数量。

链接：

在 JNIEnv 接口函数表中的索引 231。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`buf`：一个直接 `java.nio.Buffer` 对象，不得为 `NULL`。

返回值：

返回与缓冲区关联的内存区域的容量。如果给定对象不是直接 `java.nio.Buffer`、该对象是未对齐的视图缓冲区且处理器架构不支持未对齐访问，或此虚拟机不支持对直接缓冲区的 JNI 访问，则返回 `-1`。

起始版本：

JDK/JRE 1.4

## 反射支持 <a id="reflection-support"></a>

如果程序员知道方法和字段的名称和类型，就可以使用 JNI 来调用 Java 方法或访问 Java 字段。Java 核心反射 API 允许程序员在运行时内省 Java 类。JNI 提供了一组转换函数，用于在 JNI 中使用的字段 ID 和方法 ID 与 Java 核心反射 API 中使用的字段对象和方法对象之间进行转换。

### FromReflectedMethod <a id="fromreflectedmethod"></a>

`jmethodID FromReflectedMethod(JNIEnv *env, jobject method);`

把一个 `java.lang.reflect.Method` 或 `java.lang.reflect.Constructor` 对象转换为方法 ID。

链接：

在 JNIEnv 接口函数表中的索引 7。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`method`：一个 `java.lang.reflect.Method` 或 `java.lang.reflect.Constructor` 对象，不得为 `NULL`。

返回值：

对应于给定 Java 反射方法的 JNI 方法 ID，或如果操作失败则返回 NULL。

起始版本：

JDK/JRE 1.2

### FromReflectedField <a id="fromreflectedfield"></a>

`jfieldID FromReflectedField(JNIEnv *env, jobject field);`

把一个 `java.lang.reflect.Field` 转换为字段 ID。

链接：

在 JNIEnv 接口函数表中的索引 8。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`field`：一个 `java.lang.reflect.Field` 对象，不得为 `NULL`。

返回值：

对应于给定 Java 反射 `field` 的 JNI 字段 ID，或如果操作失败则返回 `NULL`。

起始版本：

JDK/JRE 1.2

### ToReflectedMethod <a id="toreflectedmethod"></a>

`jobject ToReflectedMethod(JNIEnv *env, jclass cls, jmethodID methodID, jboolean isStatic);`

把派生自 `cls` 的方法 ID 转换为 `java.lang.reflect.Method` 或 `java.lang.reflect.Constructor` 对象。如果该方法 ID 引用静态字段，则 `isStatic` 必须置为 `JNI_TRUE`，否则置为 `JNI_FALSE`。

失败时抛出 `OutOfMemoryError` 并返回 0。

链接：

在 JNIEnv 接口函数表中的索引 9。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`cls`：一个 Java 类对象，不得为 `NULL`。

`methodID`：一个方法 ID，不得为 `NULL`。

`isStatic`：表示给定 `methodID` 是否为静态方法。

返回值：

返回与给定 `methodID` 对应的 `java.lang.reflect.Method` 或 `java.lang.reflect.Constructor` 实例，或如果操作失败则返回 `NULL`。

起始版本：

JDK/JRE 1.2

### ToReflectedField <a id="toreflectedfield"></a>

`jobject ToReflectedField(JNIEnv *env, jclass cls, jfieldID fieldID, jboolean isStatic);`

把派生自 `cls` 的字段 ID 转换为 `java.lang.reflect.Field` 对象。如果 `fieldID` 引用静态字段，则 `isStatic` 必须置为 `JNI_TRUE`，否则置为 `JNI_FALSE`。

失败时抛出 `OutOfMemoryError` 并返回 0。

链接：

在 JNIEnv 接口函数表中的索引 12。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`cls`：一个 Java 类对象，不得为 `NULL`。

`fieldID`：一个字段 ID，不得为 `NULL`。

`isStatic`：表示给定 `fieldID` 是否为静态字段。

返回值：

返回与给定 `fieldID` 对应的 `java.lang.reflect.Field` 实例，或如果操作失败则返回 `NULL`。

起始版本：

JDK/JRE 1.2

## Java 虚拟机接口 <a id="java-vm-interface"></a>

### GetJavaVM <a id="getjavavm"></a>

`jint GetJavaVM(JNIEnv *env, JavaVM **vm);`

返回与当前线程关联的 Java 虚拟机接口（用于调用 API）。结果放置在第二个参数 `vm` 所指向的位置。

链接：

在 JNIEnv 接口函数表中的索引 219。

参数：

`env`：JNI 接口指针，不得为 `NULL`。

`vm`：指向结果存放位置的指针，不得为 `NULL`。

返回值：

成功返回 "0"；失败返回负值。
