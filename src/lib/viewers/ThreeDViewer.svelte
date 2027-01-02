<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import * as THREE from 'three';
  import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
  import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
  import { STLLoader } from 'three/addons/loaders/STLLoader.js';
  import { OBJLoader } from 'three/addons/loaders/OBJLoader.js';
  import { dataset } from '../stores/dataset.svelte';
  import { selection } from '../stores/selection.svelte';
  import { detectModelFormat } from '../types/data';
  import { loadSpectaclesModel } from './spectacles-loader';

  let containerEl: HTMLDivElement;
  let renderer: THREE.WebGLRenderer | null = null;
  let scene: THREE.Scene;
  let camera: THREE.PerspectiveCamera;
  let controls: OrbitControls;
  let currentModel: THREE.Object3D | null = null;
  let animationId: number;

  /** Which 3D column to display */
  let activeThreeDCol = $state<string>('');

  $effect(() => {
    const cols = dataset.threeDColumns;
    // Also when another dataset, with other columns, was loaded.
    if (cols.length > 0 && !cols.some((c) => c.originalName === activeThreeDCol)) {
      activeThreeDCol = cols[0].originalName;
    }
  });

  let modelPath = $derived.by(() => {
    if (!selection.highlighted || !activeThreeDCol) return '';
    const path = selection.highlighted[activeThreeDCol];
    return typeof path === 'string' ? path : '';
  });
  let modelUrl = $derived(dataset.resolveAssetUrl(modelPath));

  onMount(() => {
    initScene();
    animate();

    const observer = new ResizeObserver(() => handleResize());
    observer.observe(containerEl);

    return () => {
      observer.disconnect();
    };
  });

  onDestroy(() => {
    cancelAnimationFrame(animationId);
    renderer?.dispose();
    controls?.dispose();
  });

  function initScene() {
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0xf3f4f6);

    camera = new THREE.PerspectiveCamera(50, 1, 0.1, 10000);
    camera.position.set(5, 5, 5);

    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setPixelRatio(window.devicePixelRatio);
    containerEl.appendChild(renderer.domElement);

    controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.05;

    // Lighting
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
    dirLight.position.set(10, 10, 10);
    scene.add(dirLight);

    const dirLight2 = new THREE.DirectionalLight(0xffffff, 0.3);
    dirLight2.position.set(-10, 5, -10);
    scene.add(dirLight2);

    // Grid
    const grid = new THREE.GridHelper(20, 20, 0xd1d5db, 0xe5e7eb);
    scene.add(grid);

    handleResize();
  }

  function handleResize() {
    if (!renderer || !containerEl) return;
    const w = containerEl.clientWidth;
    const h = containerEl.clientHeight;
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
    renderer.setSize(w, h);
  }

  function animate() {
    animationId = requestAnimationFrame(animate);
    controls?.update();
    renderer?.render(scene, camera);
  }

  async function loadModel(url: string, path: string) {
    // Remove previous model
    if (currentModel) {
      scene.remove(currentModel);
      currentModel = null;
    }

    if (!url) return;

    // The path, not the URL: files from a ZIP have blob: URLs without an extension.
    const format = detectModelFormat(path);

    try {
      let object: THREE.Object3D;

      if (format === 'gltf' || format === 'glb') {
        const loader = new GLTFLoader();
        const gltf = await loader.loadAsync(url);
        object = gltf.scene;
      } else if (format === 'stl') {
        const loader = new STLLoader();
        const geometry = await loader.loadAsync(url);
        const material = new THREE.MeshPhongMaterial({
          color: 0x4a90d9,
          specular: 0x111111,
          shininess: 30,
        });
        object = new THREE.Mesh(geometry, material);
      } else if (format === 'obj') {
        const loader = new OBJLoader();
        object = await loader.loadAsync(url);
      } else if (format === 'json') {
        object = await loadSpectaclesModel(url);
      } else {
        console.warn(`Unsupported 3D format: ${url}`);
        return;
      }

      // Scale and position the model so it sits on the grid (y=0)
      const box = new THREE.Box3().setFromObject(object);
      const center = box.getCenter(new THREE.Vector3());
      const size = box.getSize(new THREE.Vector3());
      const maxDim = Math.max(size.x, size.y, size.z);
      const scale = 5 / maxDim;

      object.scale.setScalar(scale);
      // Recompute bounding box after scaling
      const scaledBox = new THREE.Box3().setFromObject(object);
      const scaledCenter = scaledBox.getCenter(new THREE.Vector3());
      // Center horizontally (X/Z) but place bottom on grid (Y=0)
      object.position.set(
        -scaledCenter.x,
        -scaledBox.min.y,
        -scaledCenter.z
      );

      scene.add(object);
      currentModel = object;

      // Adjust camera to look at model center
      const finalBox = new THREE.Box3().setFromObject(object);
      const finalCenter = finalBox.getCenter(new THREE.Vector3());
      camera.position.set(5, 5, 5);
      controls.target.copy(finalCenter);
      controls.update();
    } catch (error) {
      console.error('Failed to load 3D model:', error);
    }
  }

  // React to model URL changes
  $effect(() => {
    loadModel(modelUrl, modelPath);
  });
</script>

<div class="w-full h-full flex flex-col bg-gray-100">
  <!-- 3D column selector -->
  {#if dataset.threeDColumns.length > 1}
    <div class="flex gap-1 p-1 bg-gray-200">
      {#each dataset.threeDColumns as col}
        <button
          class="px-2 py-0.5 text-xs rounded transition-colors
            {activeThreeDCol === col.originalName
              ? 'bg-blue-600 text-white'
              : 'text-gray-500 hover:text-gray-700'}"
          onclick={() => (activeThreeDCol = col.originalName)}
        >
          {col.displayName}
        </button>
      {/each}
    </div>
  {/if}

  <div bind:this={containerEl} class="flex-1 relative">
    {#if !modelUrl && !selection.highlighted}
      <div class="absolute inset-0 flex items-center justify-center text-gray-400 text-sm pointer-events-none">
        Hover or click a design to view 3D model
      </div>
    {/if}
  </div>
</div>
