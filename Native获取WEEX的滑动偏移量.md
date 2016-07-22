WXSDKInstance 提供了一个registerOnWXScrollListener 方法，实现OnWXScrollListener接口可以监听滑动偏移量。

Listener接口定义如下：

```
package com.taobao.weex.common;

import android.support.v7.widget.RecyclerView;
import android.view.View;


public interface OnWXScrollListener {

 
  int IDLE = RecyclerView.SCROLL_STATE_IDLE;
  
  int DRAGGING = RecyclerView.SCROLL_STATE_DRAGGING;
  
  int SETTLING = RecyclerView.SCROLL_STATE_SETTLING;

  void onScrolled(View view, int x, int y);

  void onScrollStateChanged(View view, int x, int y, int newState);
}
```