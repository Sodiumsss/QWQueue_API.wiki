当你请求API后，通常服务端会返回R。

```java
public class R {
    private int code;
    private String message;
    private Object data;

    public static R success() {
        R r = new R();
        r.setCode(1);
        return r;
    }
    
    public static R error() {
        R r = new R();
        r.setCode(0);
        return r;
    }

}
```

code为1：请求成功。

code为0：请求失败。