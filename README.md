# S2Arm 셸 빌드 (개인용)

아이패드 S2Arm 의 iOS 셸을 직접 빌드하기 위한 저장소입니다. Mac 이 없으므로 GitHub Actions 의 `xcode-27` 러너에서 빌드합니다.

## 구성

- `.github/workflows/build-shell.yml`: 업스트림 `jhaizhou-ops/S2Arm` 을 태그(기본 `v0.6.13`)로 받고, `patches/*.patch` 를 얹은 뒤 `pack/shell_build.sh` 로 셸을 만듭니다.
  - 결과는 아티팩트 `s2arm-shell-<태그>` (`shell.zip` = `shell/root/` + `shell/manifest.json`).
  - 실행 요약에 `shellId` / `chain` 을 원본과 비교한 표가 나옵니다.
- `patches/`: 우리 수정. 비어 있으면 원본 그대로 빌드합니다.

## 원본 0.6.13 셸 (PC 런처 `%LOCALAPPDATA%\Programs\S2Arm\Shell\manifest.json`)

- 소스: 태그 `v0.6.13` = `1b2ea2654750b1395d1b6a95cc8a9d4ab82def1a`
- Xcode 27.1, iOS SDK 27, iOS 최소 18.0
- `shellId` `62356334c0b42110`, `chain` `0be3f28548fd`

## 1단계 확인 (패치 없음)

1. Actions → build-shell → Run workflow (기본값 그대로).
2. 요약 표에서 `shellId` 와 `chain` 이 원본과 같으면, 같은 셸을 다시 만들 수 있다는 뜻입니다.
3. 아티팩트를 받아 런처의 `Shell\` 과 바꾸고 S2Arm.ipa 를 내보내 SideStore 로 설치하면 실제 동작까지 확인됩니다.

## 업스트림 업데이트 때

- `ref` 를 새 태그로, `expect_shell_id` / `expect_chain` 을 새 런처의 `Shell\manifest.json` 값으로 넣고 실행합니다.
- 패치가 안 맞으면 "패치 얹기" 단계에서 실패하니 그 패치만 고칩니다.
- 아이패드가 게임을 받아들이는 기준은 `S2A_HOST_ABI` (runtime/include/s2a_host_abi.h) 와 `chain` 입니다. 셸 UI 만 고치면 원본 런처가 만든 게임을 그대로 씁니다.
