**关于Cookie工具的使用方法：**  
1. 从域名抓取数据包：`https://upms.startimestv.com/play-service/v1/aaa/program-contents/ad-gslb`  
2. 从请求头中提取 **Authorization 认证数据**  

---

###  关键注意事项：  
1. **Cookie兼容性**  
   → **不可跨视频类型通用**，不同视频源需要独立Cookie  

2. **配置定制化**  
   → 需根据实际需求修改源码中的**请求头**配置  

3. **IP一致性**  
   → **所有设备必须使用相同公网IP**  