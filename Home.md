# 3D 버튼 클릭 영역/우선순위/타이트 bbox 적용법 (Three.js, React)

## 1. 버튼 PNG의 불투명(opaque) 영역만 감싸는 타이트한 bbox 측정<br>
Python 등으로 알파값 > 0인 영역의 min_x, min_y, width, height를 구함<br>
예시:<br>
`  const buttonBBoxes = {<br>
    sun:    { min_x: 0,    min_y: 268,  width: 895,  height: 589 },<br>
    path:   { min_x: 0,    min_y: 419,  width: 1827, height: 1381 },<br>
    sign:   { min_x: 1580, min_y: 619,  width: 420,  height: 818 },<br>
    bridge: { min_x: 0,    min_y: 857,  width: 964,  height: 443 },<br>
  };`


## 2. planeGeometry/position 계산은 bbox 기준
2D bbox를 3D 좌표계로 변환하는 함수 사용<br>
`  function bboxCenterTo3D({min_x, min_y, width, height}) {
    const center_x = min_x + width / 2;
    const center_y = min_y + height / 2;
    const left = center_x / 2000;
    const top = center_y / 1800;
    const posX = (left - 0.5) * roomWidth;
    const posY = (0.5 - top) * roomHeight;
    return [posX, posY];
  }
  function bboxTo3D({width, height}) {
    return [width / 2000 * roomWidth, height / 1800 * roomHeight];
  }`

## 3. 텍스처 repeat/offset은 loadTexture에서 바로 적용
onBeforeCompile 대신, 텍스처 로드 시 repeat/offset을 바로 세팅<br>
`  const loadTexture = (path, uvTransform) => {
    return textureLoader.load(path, texture => {
      texture.wrapS = texture.wrapT = THREE.RepeatWrapping;
      texture.repeat.set(1, 1);
      Object.assign(texture, textureSettings);
      if (uvTransform) {
        texture.repeat.set(...uvTransform.repeat);
        texture.offset.set(...uvTransform.offset);
      }
    });
  };
  function getUVTransform({min_x, min_y, width, height}) {
    const repeatX = width / 2000;
    const repeatY = height / 1800;
    const offsetX = min_x / 2000;
    const offsetY = 1 - (min_y + height) / 1800;
    return { repeat: [repeatX, repeatY], offset: [offsetX, offsetY] };
  }`

## 4. 버튼 z값(레이어 순서)로 클릭 우선순위 조정
겹치는 영역이 있을 때 클릭 우선순위가 필요한 경우 z값을 조정<br>
`  <mesh position={[...bboxCenterTo3D(buttonBBoxes.sun), 0.4]} ... />
  <mesh position={[...bboxCenterTo3D(buttonBBoxes.sign), 0.3]} ... />
  <mesh position={[...bboxCenterTo3D(buttonBBoxes.bridge), 0.25]} ... />
  <mesh position={[...bboxCenterTo3D(buttonBBoxes.path), 0.2]} ... />`

## 5. onBeforeCompile은 사용하지 않음
텍스처 repeat/offset은 loadTexture에서 처리

### 전체 버튼 예시 코드
`<mesh position={[...bboxCenterTo3D(buttonBBoxes.sun), 0.4]} onClick={...}>
  <planeGeometry args={[...bboxTo3D(buttonBBoxes.sun)]} />
  <meshBasicMaterial map={walkpathTextures.sun} transparent alphaTest={0.01} />
</mesh>
<mesh position={[...bboxCenterTo3D(buttonBBoxes.sign), 0.3]} onClick={...}>
  <planeGeometry args={[...bboxTo3D(buttonBBoxes.sign)]} />
  <meshBasicMaterial map={walkpathTextures.sign} transparent alphaTest={0.01} />
</mesh>
<mesh position={[...bboxCenterTo3D(buttonBBoxes.bridge), 0.25]} onClick={...}>
  <planeGeometry args={[...bboxTo3D(buttonBBoxes.bridge)]} />
  <meshBasicMaterial map={walkpathTextures.bridge} transparent alphaTest={0.01} />
</mesh>
<mesh position={[...bboxCenterTo3D(buttonBBoxes.path), 0.2]} onClick={...}>
  <planeGeometry args={[...bboxTo3D(buttonBBoxes.path)]} />
  <meshBasicMaterial map={walkpathTextures.path} transparent alphaTest={0.01} />
</mesh>`