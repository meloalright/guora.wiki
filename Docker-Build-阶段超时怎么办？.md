部分开发者如 build 阶段被墙超时可以尝试修改 `docker-compose.yaml`

直接使用最新的 guora 镜像

```diff
   guora:
-    build: .
+    image: meloalright/guora:latest
     depends_on:
       - redis-db
     restart: always
```