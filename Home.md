# WEEX 问题汇总：

### 64位兼容问题：
出现[WXBridgeManager] invokeCallJSBatch: framework.js uninitialized.请确认一下当前手机CPU类型。
如果是64位请在app.gradle添加如下配置：

```
android {
    defaultConfig {
        ndk {
            abiFilters "armeabi-v7a"
            abiFilters "x86"
            abiFilters "armeabi"
        }
    }
}
```

### Native 调用 JS 函数方法  
`    WXSDKManager.getInstance().callback(String instanceId, String funcId, Map<String, Object> data);`
