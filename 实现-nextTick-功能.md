# 实现 nextTick 功能
## 场景


Vue3 的视图更新是异步的
修改 ref 和 reactive 等响应式数据，并不会立即触发 DOM 的修改。
