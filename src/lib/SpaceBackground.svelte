<script>
  import { onMount } from 'svelte';
  import * as THREE from 'three';

  let container;

  const createParticleField = (count, spread, colorFn, positionFn) => {
    const positions = new Float32Array(count * 3);
    const colors = new Float32Array(count * 3);

    for (let i = 0; i < count; i += 1) {
      const p = positionFn(i, spread);
      positions[i * 3] = p.x;
      positions[i * 3 + 1] = p.y;
      positions[i * 3 + 2] = p.z;

      const c = colorFn(i, spread, p.radius ?? spread * 0.5, p.meta);
      colors[i * 3] = c.r;
      colors[i * 3 + 1] = c.g;
      colors[i * 3 + 2] = c.b;
    }

    const geometry = new THREE.BufferGeometry();
    geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
    geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
    return geometry;
  };

  const buildSpiral = (count, spread, size) => {
    const inside = new THREE.Color('#ff6030');
    const outside = new THREE.Color('#1b3984');
    const geometry = createParticleField(
      count,
      spread,
      (_, s, radius) => inside.clone().lerp(outside, radius / s),
      (i, s) => {
        const radius = Math.random() * s;
        const spinAngle = radius * 0.02;
        const branchAngle = (i % 3) * ((2 * Math.PI) / 3);
        return {
          x: Math.cos(branchAngle + spinAngle) * radius + (Math.random() - 0.5) * 20,
          y: (Math.random() - 0.5) * 20,
          z: Math.sin(branchAngle + spinAngle) * radius + (Math.random() - 0.5) * 20,
          radius
        };
      }
    );

    return new THREE.Points(
      geometry,
      new THREE.PointsMaterial({
        size,
        sizeAttenuation: true,
        depthWrite: false,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending,
        opacity: 0.88
      })
    );
  };

  const buildElliptical = (count, spread, size) => {
    const inside = new THREE.Color('#ffaa00');
    const outside = new THREE.Color('#ff6600');
    const geometry = createParticleField(
      count,
      spread,
      (_, s, radius) => inside.clone().lerp(outside, radius / s),
      (_, s) => {
        const angle = Math.random() * Math.PI * 2;
        const radius = Math.random() * s;
        const ellipseRatio = 0.6;
        return {
          x: Math.cos(angle) * radius + (Math.random() - 0.5) * 10,
          y: (Math.random() - 0.5) * s * 0.3,
          z: Math.sin(angle) * radius * ellipseRatio + (Math.random() - 0.5) * 10,
          radius
        };
      }
    );

    return new THREE.Points(
      geometry,
      new THREE.PointsMaterial({
        size,
        sizeAttenuation: true,
        depthWrite: false,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending,
        opacity: 0.7
      })
    );
  };

  const buildIrregular = (count, spread, size) => {
    const palette = [new THREE.Color('#ff00ff'), new THREE.Color('#8800ff'), new THREE.Color('#4400ff')];
    const geometry = createParticleField(
      count,
      spread,
      (_, __, ___, meta) => palette[meta.cluster],
      (_, s) => {
        const cluster = Math.floor(Math.random() * 3);
        const offset = [
          [s * 0.3, 0, 0],
          [-s * 0.2, s * 0.2, 0],
          [0, -s * 0.1, s * 0.3]
        ][cluster];

        return {
          x: (Math.random() - 0.5) * s * 0.8 + offset[0] + (Math.random() - 0.5) * 30,
          y: (Math.random() - 0.5) * s * 0.6 + offset[1] + (Math.random() - 0.5) * 30,
          z: (Math.random() - 0.5) * s * 0.8 + offset[2] + (Math.random() - 0.5) * 30,
          meta: { cluster }
        };
      }
    );

    return new THREE.Points(
      geometry,
      new THREE.PointsMaterial({
        size,
        sizeAttenuation: true,
        depthWrite: false,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending,
        opacity: 0.8
      })
    );
  };

  const buildBarred = (count, spread, size) => {
    const inside = new THREE.Color('#00ffaa');
    const outside = new THREE.Color('#0088ff');
    const geometry = createParticleField(
      count,
      spread,
      (_, s, radius) => inside.clone().lerp(outside, radius / s),
      (_, s) => {
        const radius = Math.random() * s;
        if (radius < s * 0.3) {
          const barAngle = (Math.random() - 0.5) * Math.PI * 0.5;
          return {
            x: Math.cos(barAngle) * radius * 2 + (Math.random() - 0.5) * 15,
            y: (Math.random() - 0.5) * 10,
            z: Math.sin(barAngle) * radius * 0.5 + (Math.random() - 0.5) * 15,
            radius
          };
        }
        const angle = Math.random() * Math.PI * 2;
        const spinAngle = radius * 0.03;
        return {
          x: Math.cos(angle + spinAngle) * radius + (Math.random() - 0.5) * 20,
          y: (Math.random() - 0.5) * 15,
          z: Math.sin(angle + spinAngle) * radius + (Math.random() - 0.5) * 20,
          radius
        };
      }
    );

    return new THREE.Points(
      geometry,
      new THREE.PointsMaterial({
        size,
        sizeAttenuation: true,
        depthWrite: false,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending,
        opacity: 0.78
      })
    );
  };

  const buildNebula = (count, spread, size) => {
    const palette = [
      new THREE.Color('#ff1493'),
      new THREE.Color('#00ffff'),
      new THREE.Color('#ff4500'),
      new THREE.Color('#9932cc'),
      new THREE.Color('#00ff7f')
    ];

    const geometry = createParticleField(
      count,
      spread,
      () => palette[Math.floor(Math.random() * palette.length)],
      (_, s) => {
        const angle = Math.random() * Math.PI * 2;
        const radius = Math.random() * s;
        return {
          x: Math.cos(angle) * radius + (Math.random() - 0.5) * 40,
          y: (Math.random() - 0.5) * s * 0.4 + (Math.random() - 0.5) * 30,
          z: Math.sin(angle) * radius + (Math.random() - 0.5) * 40
        };
      }
    );

    return new THREE.Points(
      geometry,
      new THREE.PointsMaterial({
        size,
        sizeAttenuation: true,
        depthWrite: false,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending,
        opacity: 0.36
      })
    );
  };

  const buildQuantum = (count, size) => {
    const geometry = createParticleField(
      count,
      1,
      () => new THREE.Color().setHSL(0.6, 1, Math.random() * 0.8 + 0.2),
      (i) => {
        const gridX = Math.floor((Math.random() - 0.5) * 20) * 15;
        const gridY = Math.floor((Math.random() - 0.5) * 20) * 15;
        const gridZ = Math.floor((Math.random() - 0.5) * 20) * 15;

        return {
          x: gridX + Math.sin(i * 0.1) * 8,
          y: gridY + Math.cos(i * 0.1) * 8,
          z: gridZ + Math.sin(i * 0.05) * 8
        };
      }
    );

    return new THREE.Points(
      geometry,
      new THREE.PointsMaterial({
        size,
        sizeAttenuation: true,
        depthWrite: false,
        transparent: true,
        vertexColors: true,
        blending: THREE.AdditiveBlending,
        opacity: 0.64
      })
    );
  };

  onMount(() => {
    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#000011');
    scene.fog = new THREE.Fog('#000011', 200, 700);

    const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.1, 1500);
    camera.position.set(0, 250, 0);
    camera.lookAt(0, 0, 0);

    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.domElement.className = 'space-bg';
    container.appendChild(renderer.domElement);

    const ambient = new THREE.AmbientLight(0xffffff, 0.1);
    const lightA = new THREE.PointLight('#ffffff', 0.5);
    lightA.position.set(100, 100, 100);
    const lightB = new THREE.PointLight('#4488ff', 0.3);
    lightB.position.set(-100, -100, -100);
    scene.add(ambient, lightA, lightB);

    const starGeometry = new THREE.BufferGeometry();
    const starCount = 5000;
    const starPositions = new Float32Array(starCount * 3);
    for (let i = 0; i < starCount; i += 1) {
      starPositions[i * 3] = (Math.random() - 0.5) * 1000;
      starPositions[i * 3 + 1] = (Math.random() - 0.5) * 1000;
      starPositions[i * 3 + 2] = (Math.random() - 0.5) * 1000;
    }
    starGeometry.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
    const stars = new THREE.Points(
      starGeometry,
      new THREE.PointsMaterial({
        color: '#c8e4ff',
        size: 1.5,
        sizeAttenuation: true,
        transparent: true,
        opacity: 0.7
      })
    );
    scene.add(stars);

    const objects = [];

    const spiral = buildSpiral(4200, 100, 0.8);
    spiral.position.set(0, 0, 0);
    scene.add(spiral);
    objects.push({ mesh: spiral, rx: 0, ry: -0.001, rz: 0 });

    const ellipticalA = buildElliptical(2000, 40, 0.5);
    ellipticalA.position.set(-200, 50, -100);
    scene.add(ellipticalA);
    objects.push({ mesh: ellipticalA, rx: -0.0001, ry: -0.00025, rz: 0 });

    const irregular = buildIrregular(1500, 35, 0.4);
    irregular.position.set(180, -40, -150);
    scene.add(irregular);
    objects.push({ mesh: irregular, rx: 0, ry: 0.0004, rz: -0.0002 });

    const barred = buildBarred(2500, 45, 0.5);
    barred.position.set(100, 80, -200);
    scene.add(barred);
    objects.push({ mesh: barred, rx: 0, ry: -0.0006, rz: 0.0002 });

    const ellipticalB = buildElliptical(1600, 30, 0.35);
    ellipticalB.position.set(-150, -60, -180);
    scene.add(ellipticalB);
    objects.push({ mesh: ellipticalB, rx: -0.00008, ry: -0.00022, rz: 0 });

    const nebulaA = buildNebula(2600, 60, 1.8);
    nebulaA.position.set(350, 100, -80);
    scene.add(nebulaA);
    objects.push({ mesh: nebulaA, rx: 0.00008, ry: 0.0002, rz: 0 });

    const nebulaB = buildNebula(2200, 50, 1.4);
    nebulaB.position.set(-380, -50, -120);
    scene.add(nebulaB);
    objects.push({ mesh: nebulaB, rx: 0.00006, ry: 0.00018, rz: 0 });

    const quantumA = buildQuantum(1800, 1.1);
    quantumA.position.set(250, -120, 50);
    scene.add(quantumA);
    objects.push({ mesh: quantumA, rx: 0.001, ry: 0, rz: 0.0005 });

    const quantumB = buildQuantum(1800, 1.2);
    quantumB.position.set(-300, 150, -50);
    scene.add(quantumB);
    objects.push({ mesh: quantumB, rx: 0.00095, ry: 0, rz: 0.00045 });

    const asteroidA = buildBarred(1400, 80, 0.22);
    asteroidA.position.set(0, 0, 0);
    scene.add(asteroidA);
    objects.push({ mesh: asteroidA, rx: 0, ry: 0.0008, rz: 0 });

    const asteroidB = buildBarred(900, 60, 0.18);
    asteroidB.position.set(200, 80, -100);
    scene.add(asteroidB);
    objects.push({ mesh: asteroidB, rx: 0, ry: 0.0006, rz: 0 });

    let frame;
    const animate = () => {
      stars.rotation.y += 0.00008;
      stars.rotation.x += 0.00003;

      objects.forEach((item) => {
        item.mesh.rotation.x += item.rx;
        item.mesh.rotation.y += item.ry;
        item.mesh.rotation.z += item.rz;
      });

      camera.position.x = Math.sin(Date.now() * 0.00012) * 14;
      camera.position.z = Math.cos(Date.now() * 0.00009) * 18;
      camera.lookAt(0, 0, 0);

      renderer.render(scene, camera);
      frame = requestAnimationFrame(animate);
    };

    const onResize = () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    };

    window.addEventListener('resize', onResize);
    animate();

    return () => {
      cancelAnimationFrame(frame);
      window.removeEventListener('resize', onResize);

      objects.forEach((item) => {
        item.mesh.geometry.dispose();
        item.mesh.material.dispose();
      });

      starGeometry.dispose();
      stars.material.dispose();
      renderer.dispose();
      if (renderer.domElement.parentNode) {
        renderer.domElement.parentNode.removeChild(renderer.domElement);
      }
    };
  });
</script>

<div bind:this={container} aria-hidden="true"></div>
