# 金山咖啡杯 · three.js

单文件 three.js 3D 场景:白瓷咖啡杯、咖啡液面、托盘,以及斜靠在杯壁上的金山 logo 牌。支持拖动旋转、滚轮缩放。

## 运行

页面通过 importmap 以 ES module 方式加载 `node_modules` 里的 three,**必须经 HTTP 打开**,直接双击 `file://` 无法运行。

```bash
npm install                      # 仅首次,需要 node_modules
python3 -m http.server 8321      # 任意静态服务器均可
```

浏览器打开 http://localhost:8321/coffee-cup.html

## 交互

- 左键拖动:环绕旋转(带阻尼)
- 滚轮:缩放(限位 1.4–6)

## 目录

```
coffee-cup.html          场景入口,全部逻辑在此单文件
coffee-assets/           logo 贴图(牌面、原始 logo)
package.json             依赖:three
```

## 实现要点

- 杯身/托盘:`LatheGeometry` 旋转成型;杯把:`TubeGeometry` 沿 CatmullRom 曲线,两端埋入杯壁
- 瓷质:`MeshPhysicalMaterial` clearcoat;环境反射:`RoomEnvironment` + PMREM
- 阴影:PCFSoft 软阴影,地面用 `ShadowMaterial` 只接阴影
- 色调映射:ACES Filmic