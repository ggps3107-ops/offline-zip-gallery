# WEBP 책장

휴대폰에서 ZIP 파일을 한 번 가져오면 WEBP 이미지를 이 브라우저의 IndexedDB에 저장하고, 책장 형태로 오프라인 열람하는 PWA입니다.

## 기능
- ZIP 여러 개 가져오기
- ZIP 내부 WEBP 이미지만 추출
- 책별 표지 및 페이지 수 표시
- 좌우 스와이프/버튼/키보드 이동
- 하단 페이지 썸네일과 페이지 위치 기억
- 책별 삭제
- 서비스 워커 캐시로 앱 화면 오프라인 실행
- 설치 가능한 모바일 PWA

## 사용법
1. HTTPS로 배포한 사이트를 Android Chrome에서 엽니다.
2. 메뉴에서 앱 설치 또는 홈 화면에 추가를 선택합니다.
3. ZIP 추가에서 휴대폰 내 파일에 있는 ZIP을 선택합니다.
4. 추출이 끝나면 책장에 표시됩니다. 이후 원본 ZIP이 없어도 앱 안에 저장된 이미지를 볼 수 있습니다.

## GitHub Pages 배포
Repository Settings → Pages → Build and deployment에서 Deploy from a branch를 선택하고 main 브랜치와 루트 폴더를 저장합니다. 잠시 후 Pages 주소에서 앱을 사용할 수 있습니다.

## 저장 관련 주의
이미지는 외부 서버나 Google Drive가 아니라 해당 브라우저의 IndexedDB에 저장됩니다. 브라우저 사이트 데이터 삭제, 앱/브라우저 제거, 기기 초기화 시 저장된 이미지가 사라질 수 있습니다. 원본 ZIP은 별도로 보관하세요. 브라우저가 저장공간을 회수할 수도 있으므로 영구 백업 용도로 사용하면 안 됩니다.

## 지원 범위
현재는 ZIP 안의 비암호화 WEBP 이미지와 일반 ZIP 압축 방식(Stored/Deflate)을 지원합니다. ZIP64, 암호화 ZIP, 다른 이미지 형식은 지원하지 않습니다. Android Chrome 최신 버전을 권장합니다.

Deployment workflow permissions updated.
