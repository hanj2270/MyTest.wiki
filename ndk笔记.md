# ndk简单实例

标签（空格分隔）： 未分类


- 1.在android中添加

```
static {
    System.loadlibaray("libname");
    //不需要lib*和扩展名,如写HelloWorld,编译时就会自动寻找libHelloWorld.cpp
}

public native String fromJNI(); //用native声明引用的方法

```

之后再project上右键->add android tools->add ndk support,输入名字(以HelloWorld为例)

工程目录下会自动生成jni文件夹,内含HelloWorld.cpp和android.mk

- 2.Android.mk是用来生成so文件的配置文件，我们来看看里面是什么：

```
LOCAL_PATH := $(call my-dir)
include $(CLEAR_VARS)

LOCAL_MODULE    := hello-jni
LOCAL_SRC_FILES := hello-jni.c

include $(BUILD_SHARED_LIBRARY)
```

include $(BUILD_SHARED_LIBRARY)表示会生成一个动态链接库，即so文件，生成的库文件名称为lib*.so
LOCAL_MODULE    := hello-jni表示将要生成一个名称为libhello-jni.so的库文件

LOCAL_SRC_FILES := hello-jni.c表示生成库文件的源文件是hello-jni.c



- 3.cpp文件中写明
```

    # include <jni.h>
    # include <string.h>

    extern "C" {

    JNIEXPORT jstring JNICALL Java_com_example_ndktest_MainActivity_HelloFromJNI(JNIEnv * env, jobject obj){
	    return env->NewStringUTF("Hello World!This is JNI.");
    }
}
```

(1)对于cpp文件，必须增加extern "c" 指名是c语言逻辑

(2)JNIEXPORT和JNICALL表示使用jni引用，用j+类型（如jstring）声明返回类型

(3)函数名以Java开头，注意首字母J必须大写，后面为native函数所在的包名和函数名，"."用下划线替代

(4)JNIEnv *env，jobject obj为默认参数，需要从java传参的话，从第三个参数开始（实例可见参考资料一）

- 4.类型对应表

| Java 类型       | 本地 C 类型  |  实际表示的 C 类型  |  说明  |
| :----:   | :----:  | :----:  | :----:  |
| boolean    | jboolean |   unsigned char  |无符号，8 位 |
|byte|	jbyte|	signed char	|有符号，8 位|
|char|	jchar|	unsigned short	|无符号，16 位|
|short	|jshort|	short	|有符号，16 位|
|int	|jint	|long	|有符号，32 位|
|long	|jlong|	__int64	|有符号，64 位|
|float	|jfloat	|float	|32 位|
|double	|jdouble|	double|	64 位|
|void	|void	|N/A	|N/A|

参考资料：

http://blog.csdn.net/wishchin/article/details/46711105

http://blog.csdn.net/yuxmdef1/article/details/17555219