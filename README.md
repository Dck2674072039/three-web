# three.js 网页使用版（r188 / 0.188.0）

这是从官方 npm 包 `three@0.188.0` 提取的 **Three.js 网页常用文件精简副本**，方便直接用于网页项目或部署到 GitHub Pages。

- 官方仓库（完整源码，约 1.7 GB）：https://github.com/mrdoob/three.js
- 官网文档 / 示例：https://threejs.org/
- 许可证：MIT（见本仓库 `LICENSE`，Copyright © 2010-2026 three.js authors）

> 说明：本仓库不是官方仓库的完整镜像，只保留网页使用所需的 build 文件和一个常用插件（OrbitControls），体积小、好上传。

## 文件说明

| 路径 | 说明 |
|---|---|
| `build/three.module.js` | ES Module 主入口（WebGL 渲染） |
| `build/three.core.js` | 核心模块，被 `three.module.js` 引用，**两个文件必须放在一起** |
| `examples/jsm/controls/OrbitControls.js` | 轨道控制器（鼠标拖动旋转 / 滚轮缩放） |
| `example.html` | 可运行示例：旋转立方体 + 轨道控制 |
| `LICENSE` | MIT 许可证，请保留 |

## 在纯 HTML 网页里使用

目录放到你的网页项目里，例如 `vendor/three/`，然后在 HTML 中用 importmap：

```html
<script type="importmap">
{
  "imports": {
    "three": "./vendor/three/build/three.module.js",
    "three/addons/": "./vendor/three/examples/jsm/"
  }
}
</script>
<script type="module">
  import * as THREE from 'three';
  import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 1000);
  camera.position.set(0, 1.5, 5);

  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(innerWidth, innerHeight);
  document.body.appendChild(renderer.domElement);

  const cube = new THREE.Mesh(
    new THREE.BoxGeometry(1, 1, 1),
    new THREE.MeshStandardMaterial({ color: 0x43d9ff })
  );
  scene.add(cube, new THREE.AmbientLight(0xffffff, 1.5));

  const controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;

  (function loop() {
    requestAnimationFrame(loop);
    cube.rotation.y += 0.01;
    controls.update();
    renderer.render(scene, camera);
  })();
</script>
```

**必须通过本地服务器打开**（ES Module 不能直接双击 `file://`）：

```bash
# 在仓库根目录执行其中一条
npx serve .
python -m http.server 8000
# 然后访问 http://localhost:8000/example.html
```

## 用 npm / Vite 项目时

如果项目本身有 `package.json`，直接装 npm 更简单：

```bash
npm install three
```

```js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
```

## 其他插件（addons）怎么加

本仓库只带了 `OrbitControls.js`。需要 `GLTFLoader.js`、`EffectComposer`、`PointerLockControls.js` 等其他插件时，可以：

1. 从官方仓库 `examples/jsm/` 对应路径下载，放到本仓库 `examples/jsm/` 相同路径下（注意部分插件还会依赖同目录或 `utils/` 下的文件，按控制台报错补齐）；或
2. 不改仓库，直接用 CDN 的 addons：

```html
<script type="importmap">
{
  "imports": {
    "three": "./build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/"
  }
}
</script>
```

## GitHub Pages 预览

仓库 Settings → Pages → Source 选 main 分支根目录 → 保存后访问：
`https://<你的用户名>.github.io/three.js/example.html`
