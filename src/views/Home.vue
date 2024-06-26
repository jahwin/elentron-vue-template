<template>
  <div class="page-wrapper">
    <div id="l-content">

    </div>

    <widgetEditor v-if="false"></widgetEditor>

    <iframe v-if="false" width="560" height="315" src="https://www.youtube.com/embed/dLEYLwLF6_o?start=3"
      title="YouTube video player" frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>


  </div>
</template>
<script>
import * as THREE from "three";
import { TextGeometry } from "three/examples/jsm/geometries/TextGeometry.js";
import { CSS3DRenderer, CSS3DObject } from "three/examples/jsm/renderers/CSS3DRenderer.js";
import { TrackballControls } from "three/examples/jsm/controls/TrackballControls.js";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls.js";
import widgetEditor from "@/components/widgetEditor.vue";
export default {
  name: "Home",
  components: {
    widgetEditor,
  },
  data: () => {
    return {
      rotationX: 0.5,
      show_box: false,
    };
  },
  mounted() {
    let vm = this;

    vm.init();
  },
  methods: {
    async getContent() { },
    init() {
      const htmlScene = new THREE.Scene();
      const webGLScene = new THREE.Scene();
      webGLScene.background = new THREE.Color(0x000000);
      const camera = new THREE.PerspectiveCamera();

      const webGlRenderer = new THREE.WebGLRenderer();
      webGlRenderer.setSize(window.innerWidth, window.innerHeight);
      document.body.appendChild(webGlRenderer.domElement);

      const htmlRenderer = new CSS3DRenderer();
      htmlRenderer.setSize(window.innerWidth, window.innerHeight);
      htmlRenderer.domElement.style.position = "absolute";
      htmlRenderer.domElement.style.top = 0;
      document.body.appendChild(htmlRenderer.domElement);

      const controls = new OrbitControls(camera, htmlRenderer.domElement);
      controls.minZoom = 0.5;
      controls.maxZoom = 2;
      controls.addEventListener("change", render);

      const light = new THREE.AmbientLight(0x404040); // soft white light
      webGLScene.add(light);
      htmlScene.add(light);

      const dirLight = new THREE.DirectionalLight(0x10d99e, 0.125);
      dirLight.position.set(0, 0, 1).normalize();
      webGLScene.add(dirLight);
      htmlScene.add(dirLight);

      const pointLight = new THREE.PointLight(0xffffff, 1.5);
      pointLight.position.set(0, 100, 90);
      webGLScene.add(pointLight);
      htmlScene.add(pointLight);

      // create the plane mesh
      var material = new THREE.MeshBasicMaterial({
        color: 0xffff00,
        side: THREE.DoubleSide,
      });
      var geometry = new THREE.PlaneGeometry(300, 300);
      var planeMesh = new THREE.Mesh(geometry, material);
      webGLScene.add(planeMesh);
      planeMesh.position.z = 0;

      // create the dom Element
      var element = document.querySelector("#l-content");
      element.style.width = 600 + "px";
      element.style.height = 300 + "px";
      element.style.opacity = 0.999;
      element.style.boxSizing = "border-box";
      const obj = new THREE.Object3D();
      var cssObject = new CSS3DObject(element);
      obj.css3dObject = cssObject;
      obj.add(cssObject);
      htmlScene.add(obj);
      // make an invisible plane for the DOM element to chop
      // clip a WebGL geometry with it.
      var material_2 = new THREE.MeshPhongMaterial({
        opacity: 0.15,
        color: new THREE.Color(0x111111),
        blending: THREE.NoBlending,
        side: THREE.DoubleSide,
      });
      var geometry_2 = new THREE.BoxGeometry(600, 300, 1);
      var mesh_2 = new THREE.Mesh(geometry_2, material_2);
      mesh_2.castShadow = true;
      mesh_2.receiveShadow = true;
      obj.lightShadowMesh = mesh_2;
      obj.add(mesh_2);
      obj.position.z = 0;

      camera.position.z = 700;
      function animate() {
        planeMesh.rotation.x = obj.rotation.x;
        planeMesh.rotation.y = obj.rotation.y;
        planeMesh.rotation.z = obj.rotation.z;
        planeMesh.position.x = obj.position.x;
        planeMesh.position.y = obj.position.y;
        planeMesh.position.z = obj.position.z;
        controls.update();
        render();
        requestAnimationFrame(animate);
      }

      function render() {
        htmlRenderer.render(htmlScene, camera);
        webGlRenderer.render(webGLScene, camera);
      }

      render();
      animate();
    },
  },
  computed: {
    color() {
      return `rgb(${this.r}, ${this.g}, ${this.b})`;
    },
  },
};
</script>

<style lang="scss">
.page-wrapper {
  position: fixed;
  top: 0px;
  left: 0px;
  right: 0px;
  bottom: 0px;
  display: flex;
  flex-direction: column;

  #browser {
    width: 100%;
    height: 100%;
  }

  #l-content {}
}
</style>
