# RequestParams请求参数类
RequestParams包含请求参数、请求header和请求协议的设置类。RequestParams有两个构造方法一个是不带参数另外一个是带HttpCycleContext请求生命周期控制实例的方法

* 添加请求参数（addFormDataPart方法）
  可以添加String, int, long, float, double, boolean, File, List<File>, FileWrapper类型

* 添加header信息（addHeader方法）
* URL编码（urlEncoder方法）
    只对参数key-value编码
* 清除参数(clear方法)
* json方式请求接口（applicationJson方法）

    参数为JSONObject，如果JSONObject为空这使用RequestParams转换成JSONObject做为请求参数
* 设置请求主体（setCustomRequestBody方法）
* 请求体传递String或JSON String（setRequestBodyString或setRequestBody方法）

