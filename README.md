<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Valentine Town - Fixes: Collision, Camera, Houses, Legs, Bullets</title>
    <style>
        body { margin: 0; overflow: hidden; cursor: crosshair; }
        canvas { display: block; }
        #hud { position: absolute; bottom: 20px; left: 20px; color: white; font-family: Arial; font-size: 30px; text-shadow: 2px 2px black; pointer-events: none; }
        #crosshair { position: absolute; top: 50%; left: 50%; color: red; font-size: 60px; transform: translate(-50%, -50%); pointer-events: none; font-weight: bold; }
        #mountHint { position: absolute; top: 20px; left: 50%; transform: translateX(-50%); color: yellow; font-family: Arial; font-size: 24px; text-shadow: 2px 2px black; pointer-events: none; }
    </style>
</head>
<body>
    <div id="hud">Health: 100% | Bandits Left: <span id="banditsCount">5</span></div>
    <div id="mountHint" style="display: none;">Press E to Mount / Dismount</div>
    <div id="crosshair">+</div>

    <script type="module">
        import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.168.0/build/three.module.js';

        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87CEEB);

        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        scene.add(new THREE.AmbientLight(0xffffff, 1.0));
        const dirLight = new THREE.DirectionalLight(0xffffff, 1.5);
        dirLight.position.set(50, 100, 50);
        scene.add(dirLight);

        const ground = new THREE.Mesh(
            new THREE.PlaneGeometry(1200, 1200),
            new THREE.MeshStandardMaterial({ color: 0x228B22 })
        );
        ground.rotation.x = -Math.PI / 2;
        scene.add(ground);

        const lake = new THREE.Mesh(
            new THREE.CircleGeometry(40, 64),
            new THREE.MeshStandardMaterial({ color: 0x4169E1, roughness: 0.1 })
        );
        lake.rotation.x = -Math.PI / 2;
        lake.position.set(-80, 0.1, -100);
        scene.add(lake);

        const sun = new THREE.Mesh(
            new THREE.SphereGeometry(20, 32, 32),
            new THREE.MeshBasicMaterial({ color: 0xffff00 })
        );
        sun.position.set(0, 150, -300);
        scene.add(sun);

        const clock = new THREE.Clock();
        let time = 0;

        let yaw = 0;
        let pitch = 0;
        const sensitivity = 0.0015;

        document.addEventListener('mousemove', (e) => {
            if (document.pointerLockElement === document.body) {
                yaw -= e.movementX * sensitivity;
                pitch -= e.movementY * sensitivity;
                pitch = Math.max(-Math.PI / 4, Math.min(Math.PI / 4, pitch));
            }
        });

        document.addEventListener('click', () => {
            document.body.requestPointerLock();
        });

        const keys = {};
        document.addEventListener('keydown', e => {
            keys[e.key.toLowerCase()] = true;
            if (e.key.toLowerCase() === 'e') handleMount();
        });
        document.addEventListener('keyup', e => keys[e.key.toLowerCase()] = false);

        const raycaster = new THREE.Raycaster();
        document.addEventListener('mousedown', shoot);

        // Player Model (same)
        const player = new THREE.Group();

        const playerTorso = new THREE.Mesh(new THREE.BoxGeometry(1.6, 2.2, 1.2), new THREE.MeshStandardMaterial({ color: 0x4169E1 }));
        playerTorso.position.y = 2.2;
        player.add(playerTorso);

        const playerVest = new THREE.Mesh(new THREE.BoxGeometry(1.8, 2.0, 1.4), new THREE.MeshStandardMaterial({ color: 0x8B4513 }));
        playerVest.position.y = 2.2;
        player.add(playerVest);

        const playerHatBase = new THREE.Mesh(new THREE.CylinderGeometry(1.3, 1.0, 0.6, 12), new THREE.MeshStandardMaterial({ color: 0x333333 }));
        playerHatBase.position.y = 4.3;
        player.add(playerHatBase);

        const playerHatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.9, 0.9, 0.8, 12), new THREE.MeshStandardMaterial({ color: 0x222222 }));
        playerHatTop.position.y = 4.8;
        player.add(playerHatTop);

        const playerHead = new THREE.Mesh(new THREE.SphereGeometry(0.8, 12, 12), new THREE.MeshStandardMaterial({ color: 0xD2B48C }));
        playerHead.position.y = 3.6;
        player.add(playerHead);

        const playerLeftArm = new THREE.Mesh(new THREE.BoxGeometry(0.5, 1.8, 0.5), new THREE.MeshStandardMaterial({ color: 0xF5F5DC }));
        playerLeftArm.position.set(-1.0, 2.5, 0);
        player.add(playerLeftArm);

        const playerRightArm = new THREE.Mesh(new THREE.BoxGeometry(0.5, 1.8, 0.5), new THREE.MeshStandardMaterial({ color: 0xF5F5DC }));
        playerRightArm.position.set(1.0, 2.5, 0);
        player.add(playerRightArm);

        const playerGun = new THREE.Mesh(new THREE.BoxGeometry(0.4, 0.3, 1.2), new THREE.MeshStandardMaterial({ color: 0x333333 }));
        playerGun.position.set(1.2, 2.0, 0.6);
        playerGun.rotation.z = Math.PI / 4;
        player.add(playerGun);

        const playerPants = new THREE.Mesh(new THREE.BoxGeometry(1.4, 1.8, 1.0), new THREE.MeshStandardMaterial({ color: 0x654321 }));
        playerPants.position.y = 0.9;
        player.add(playerPants);

        const playerLeftBoot = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.8, 1.0), new THREE.MeshStandardMaterial({ color: 0x222222 }));
        playerLeftBoot.position.set(-0.5, 0.4, 0);
        player.add(playerLeftBoot);

        const playerRightBoot = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.8, 1.0), new THREE.MeshStandardMaterial({ color: 0x222222 }));
        playerRightBoot.position.set(0.5, 0.4, 0);
        player.add(playerRightBoot);

        const playerBelt = new THREE.Mesh(new THREE.CylinderGeometry(1.0, 1.0, 0.2, 16), new THREE.MeshStandardMaterial({ color: 0x8B4513 }));
        playerBelt.rotation.x = Math.PI / 2;
        playerBelt.position.y = 1.8;
        player.add(playerBelt);

        for (let i = 0; i < 6; i++) {
            const bullet = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 0.4, 8), new THREE.MeshStandardMaterial({ color: 0xC0C0C0 }));
            bullet.rotation.x = Math.PI / 2;
            bullet.position.set(Math.sin(i * Math.PI / 3) * 1.0, 1.8, Math.cos(i * Math.PI / 3) * 0.6);
            player.add(bullet);
        }

        player.position.set(0, 0, 0);
        scene.add(player);

        let isRiding = false;
        let currentMount = null;
        const horseDistance = 5;

        // Horse Model (legs fix - lower legs ground touch)
        const horse = new THREE.Group();
        const horseBody = new THREE.Mesh(new THREE.BoxGeometry(4, 2.5, 8), new THREE.MeshStandardMaterial({ color: 0x8B4513 }));
        horseBody.position.y = 2.5; // Adjusted for legs visibility
        horse.add(horseBody);

        const horseHead = new THREE.Mesh(new THREE.BoxGeometry(2, 1.5, 2.5), new THREE.MeshStandardMaterial({ color: 0xD2691E }));
        horseHead.position.set(0, 3.5, 4);
        horse.add(horseHead);

        const horseTail = new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.5, 2, 8), new THREE.MeshStandardMaterial({ color: 0x654321 }));
        horseTail.position.set(0, 3, -4);
        horseTail.rotation.x = Math.PI / 2;
        horse.add(horseTail);

        const legMat = new THREE.MeshStandardMaterial({ color: 0x654321 });
        horse.legJoints = [];
        for (let i = 0; i < 4; i++) {
            const upperLeg = new THREE.Mesh(new THREE.BoxGeometry(0.6, 1.5, 0.6), legMat);
            const lowerLeg = new THREE.Mesh(new THREE.BoxGeometry(0.5, 1.5, 0.5), legMat);
            upperLeg.position.y = 1.25; // Adjusted position
            lowerLeg.position.y = -1.25;
            upperLeg.add(lowerLeg);
            upperLeg.position.set(
                (i % 2 === 0 ? -1.5 : 1.5),
                0.75,
                (i < 2 ? 2.5 : -2.5)
            );
            horse.add(upperLeg);
            horse.legJoints.push(lowerLeg);
        }
        horse.position.set(20, 0, 0);
        scene.add(horse);

        // Bandits (same size as player)
        const bandits = [];
        const banditHealth = [];
        for (let i = 0; i < 5; i++) {
            const bandit = new THREE.Group();
            const bTorso = new THREE.Mesh(new THREE.BoxGeometry(1.6, 2.2, 1.2), new THREE.MeshStandardMaterial({ color: Math.random() > 0.5 ? 0xff0000 : 0x00ff00 }));
            bTorso.position.y = 2.2;
            bandit.add(bTorso);
            const bHat = new THREE.Mesh(new THREE.CylinderGeometry(1.3, 1.0, 0.6, 12), new THREE.MeshStandardMaterial({ color: 0x000000 }));
            bHat.position.y = 4.3;
            bandit.add(bHat);
            const bLeftLeg = new THREE.Mesh(new THREE.BoxGeometry(0.6, 1.8, 0.6), new THREE.MeshStandardMaterial({ color: 0x222222 }));
            bLeftLeg.position.set(-0.5, 0.9, 0);
            bandit.add(bLeftLeg);
            const bRightLeg = new THREE.Mesh(new THREE.BoxGeometry(0.6, 1.8, 0.6), new THREE.MeshStandardMaterial({ color: 0x222222 }));
            bRightLeg.position.set(0.5, 0.9, 0);
            bandit.add(bRightLeg);
            bandit.position.set(Math.random() * 100 - 50, 0, Math.random() * 100 - 150);
            scene.add(bandit);
            bandits.push(bandit);
            banditHealth.push(100);
            bandit.leftLeg = bLeftLeg;
            bandit.rightLeg = bRightLeg;
        }
        document.getElementById('banditsCount').textContent = bandits.length;

        // Better Houses (with roof, porch, windows)
        const houses = [];
        const houseMat = new THREE.MeshStandardMaterial({ color: 0x8B4513 });
        const windowMat = new THREE.MeshStandardMaterial({ color: 0x87CEEB, transparent: true, opacity: 0.5 });
        for (let i = 0; i < 6; i++) {
            const house = new THREE.Group();
            const houseBase = new THREE.Mesh(new THREE.BoxGeometry(25, 10, 30), houseMat);
            houseBase.position.y = 5;
            house.add(houseBase);

            // Roof
            const roof = new THREE.Mesh(new THREE.ConeGeometry(30, 15, 4), houseMat);
            roof.rotation.y = Math.PI / 4;
            roof.position.y = 15;
            house.add(roof);

            // Porch
            const porch = new THREE.Mesh(new THREE.BoxGeometry(10, 2, 30), houseMat);
            porch.position.set(0, 1, 0);
            house.add(porch);

            // Windows (4 small)
            for (let j = 0; j < 4; j++) {
                const window = new THREE.Mesh(new THREE.BoxGeometry(4, 5, 0.2), windowMat);
                window.position.set((j % 2 === 0 ? -10 : 10), 5, (j < 2 ? -15 : 15));
                house.add(window);
            }

            house.position.set((i % 3 - 1) * 40, 0, -150 + Math.floor(i / 3) * 50);
            scene.add(house);
            houses.push(houseBase); // Use base for collision
        }

        const treeTrunkMat = new THREE.MeshStandardMaterial({ color: 0x8b4513 });
        const treeFoliageMat = new THREE.MeshStandardMaterial({ color: 0x228b22 });
        const trees = [];
        for (let i = 0; i < 20; i++) {
            const trunk = new THREE.Mesh(new THREE.CylinderGeometry(1.2, 1.2, 12, 8), treeTrunkMat);
            trunk.position.set(Math.random() * 300 - 150, 6, Math.random() * 300 - 150);
            scene.add(trunk);
            const foliage1 = new THREE.Mesh(new THREE.ConeGeometry(6, 18, 8), treeFoliageMat);
            foliage1.position.set(trunk.position.x, trunk.position.y + 12, trunk.position.z);
            scene.add(foliage1);
            trees.push(trunk); // Collision for trunk
        }

        // Animals (legs fix - lower position)
        const animals = [];
        for (let i = 0; i < 4; i++) {
            const deer = new THREE.Group();
            const dBody = new THREE.Mesh(new THREE.BoxGeometry(2, 1.8, 4), new THREE.MeshStandardMaterial({ color: 0xD2691E }));
            dBody.position.y = 2; // Adjusted for legs
            deer.add(dBody);
            const dLeftLeg = new THREE.Mesh(new THREE.BoxGeometry(0.4, 2.0, 0.4), new THREE.MeshStandardMaterial({ color: 0x8B4513 }));
            dLeftLeg.position.set(-0.8, 0, 1);
            deer.add(dLeftLeg);
            const dRightLeg = new THREE.Mesh(new THREE.BoxGeometry(0.4, 2.0, 0.4), new THREE.MeshStandardMaterial({ color: 0x8B4513 }));
            dRightLeg.position.set(0.8, 0, 1);
            deer.add(dRightLeg);
            deer.position.set(Math.random() * 200 - 100, 0, Math.random() * 200 - 100);
            scene.add(deer);
            animals.push(deer);
            deer.leftLeg = dLeftLeg;
            deer.rightLeg = dRightLeg;
        }

        // Mountains
        const mountains = [];
        const mountainMat = new THREE.MeshStandardMaterial({ color: 0x556B2F });
        for (let i = 0; i < 6; i++) {
            const mountain = new THREE.Mesh(
                new THREE.ConeGeometry(50 + Math.random() * 20, 80 + Math.random() * 40, 8),
                mountainMat
            );
            mountain.position.set(Math.random() * 400 - 200, 0, Math.random() * 400 - 200 - 200);
            scene.add(mountain);
            mountains.push(mountain);
        }

        let shootAnimTime = 0;
        const bullets = []; // For bullet projectiles

        function handleMount() {
            if (!currentMount) {
                const dist = player.position.distanceTo(horse.position);
                if (dist < horseDistance) {
                    currentMount = horse;
                    isRiding = true;
                    player.visible = false;
                }
            } else {
                isRiding = false;
                player.visible = true;
                player.position.copy(currentMount.position);
                player.position.y = 0;
                currentMount = null;
            }
            document.getElementById('mountHint').style.display = currentMount ? 'block' : 'none';
        }

        function shoot() {
            if (!document.pointerLockElement) return;
            raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
            const intersects = raycaster.intersectObjects(bandits, true);
            if (intersects.length > 0) {
                const hitBandit = intersects[0].object.parent;
                const idx = bandits.indexOf(hitBandit);
                if (idx > -1) {
                    banditHealth[idx] -= 100;
                    if (banditHealth[idx] <= 0) {
                        scene.remove(hitBandit);
                        bandits.splice(idx, 1);
                        banditHealth.splice(idx, 1);
                        document.getElementById('banditsCount').textContent = bandits.length;
                    }
                }
            }
            shootAnimTime = 0.3;

            // Bullet projectile
            const bullet = new THREE.Mesh(
                new THREE.SphereGeometry(0.2, 8, 8),
                new THREE.MeshStandardMaterial({ color: 0xff0000 })
            );
            bullet.position.copy(playerGun.position.add(player.position));
            bullet.velocity = camera.getWorldDirection(new THREE.Vector3()).multiplyScalar(100);
            scene.add(bullet);
            bullets.push(bullet);
        }

        function checkCollision(position) {
            const playerBox = new THREE.Box3().setFromCenterAndSize(position, new THREE.Vector3(3, 5, 3)); // Smaller box
            for (let obj of [...mountains, ...trees, ...houses]) {
                const objBox = new THREE.Box3().setFromObject(obj);
                objBox.expandByScalar(-5); // Smaller collision for accuracy
                if (playerBox.intersectsBox(objBox)) return true;
            }
            return false;
        }

        function updateAnimations(movingEntity, leftLeg, rightLeg, speedMult = 1) {
            const animSpeed = time * 8 * speedMult;
            leftLeg.rotation.x = Math.sin(animSpeed) * 0.5;
            rightLeg.rotation.x = -Math.sin(animSpeed) * 0.5;
            leftLeg.rotation.z = Math.cos(animSpeed * 0.5) * 0.2;
            rightLeg.rotation.z = Math.cos(animSpeed * 0.5) * -0.2;
        }

        function animate() {
            requestAnimationFrame(animate);
            const delta = clock.getDelta();
            time += delta;
            const speed = (isRiding ? 35 : 20) * delta;

            const movingObj = isRiding ? currentMount : player;
            const forward = new THREE.Vector3();
            camera.getWorldDirection(forward);
            forward.y = 0;
            forward.normalize();
            const right = new THREE.Vector3();
            right.crossVectors(forward, new THREE.Vector3(0, 1, 0)).normalize();

            let isMoving = false;
            let newPosition = movingObj.position.clone();

            if (keys['w']) newPosition.add(forward.clone().multiplyScalar(speed));
            if (keys['s']) newPosition.add(forward.clone().multiplyScalar(-speed));
            if (keys['a']) newPosition.add(right.clone().multiplyScalar(-speed));
            if (keys['d']) newPosition.add(right.clone().multiplyScalar(speed));

            if (!checkCollision(newPosition)) {
                movingObj.position.copy(newPosition);
                isMoving = true;
            }

            if (isMoving) {
                movingObj.lookAt(movingObj.position.clone().add(forward));
            }

            if (player.visible) {
                updateAnimations(player, playerLeftArm, playerRightArm);
                if (shootAnimTime > 0) {
                    shootAnimTime -= delta;
                    playerRightArm.rotation.x = -0.5 + shootAnimTime * 2;
                    playerRightArm.rotation.z = 0.3;
                } else {
                    playerRightArm.rotation.set(0, 0, 0);
                }
            }

            if (horse.legJoints) {
                const horseSpeed = isRiding ? 1.5 : 0.8;
                horse.legJoints.forEach((leg, i) => {
                    leg.rotation.x = Math.sin(time * 12 * horseSpeed + i) * 0.6;
                });
            }

            bandits.forEach((b, idx) => {
                let bNewPos = b.position.clone();
                bNewPos.x += Math.sin(time + b.position.z * 0.1) * delta * 3;
                bNewPos.z += Math.cos(time + b.position.x * 0.1) * delta * 3;
                if (!checkCollision(bNewPos)) b.position.copy(bNewPos);
                updateAnimations(b, b.leftLeg, b.rightLeg, 0.7);
            });

            animals.forEach(a => {
                let aNewPos = a.position.clone();
                aNewPos.x += Math.sin(time * 1.5 + a.position.z) * delta * 6;
                aNewPos.z += Math.cos(time * 1.5 + a.position.x) * delta * 6;
                if (!checkCollision(aNewPos)) a.position.copy(aNewPos);
                updateAnimations(a, a.leftLeg, a.rightLeg, 1.2);
            });

            // Bullet update
            bullets.forEach((b, i) => {
                b.position.add(b.velocity.clone().multiplyScalar(delta));
                if (time - b.userData.startTime > 2) {
                    scene.remove(b);
                    bullets.splice(i, 1);
                }
            });

            const camDist = isRiding ? 20 : 15; // Closer camera
            const camHeight = isRiding ? 15 : 12;
            const horizontalOffset = new THREE.Vector3(0, 0, -camDist).applyAxisAngle(new THREE.Vector3(0, 1, 0), yaw);
            camera.position.copy(movingObj.position.clone().add(new THREE.Vector3(0, camHeight, 0))).add(horizontalOffset);
            camera.lookAt(movingObj.position.x, movingObj.position.y + (isRiding ? 4 : 3), movingObj.position.z);

            document.getElementById('mountHint').style.display = (currentMount || player.position.distanceTo(horse.position) < horseDistance * 1.5) ? 'block' : 'none';

            renderer.render(scene, camera);
        }
        animate();

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
