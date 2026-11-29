# 사쿠란보 청음실

[공개 청음실](https://app.jehyunlee.dev/sakuranbo_yena/) · [논문 PDF](https://app.jehyunlee.dev/sakuranbo_yena/assets/report-204f143dacda4de8.pdf) · [LaTeX 원고](https://github.com/jehyunlee/app_sakuranbo_yena/releases/download/paper-source/paper-source-r4-189ebe6a8d47.zip)

오오츠카 아이 원곡과 최예나·리례·왕보라의 한국어 가창을 원곡 시간축에서 비교합니다. 가수 선택과 위치를 URL에 공유할 수 있습니다.

## 분석 녹음 출처

[네 가창의 영상과 전체 URL](https://app.jehyunlee.dev/sakuranbo_yena/#recording-sources)은 논문 제2절에서 각각 인용한 YouTube 녹음입니다. 참고문헌 [11]·[7]·[12]·[13]에는 인쇄본에서도 읽을 수 있는 전체 주소가 있습니다.

## 서론과 1차 출처

[원곡과 최예나의 리메이크](https://app.jehyunlee.dev/sakuranbo_yena/#paper-intro)에서 음반사 발매 기록, 오리콘 자체 집계, 아이즈원·최예나의 공식 약력과 제작사 자료를 확인할 수 있습니다. 가사 대조 자료와 초 단위 분석에 쓴 영상은 구분합니다.

## 일본어 원곡과 번안 세 종 개정판

[개정 비교](https://app.jehyunlee.dev/sakuranbo_yena/#r3-comparison) · [다섯 파트 해설](https://app.jehyunlee.dev/sakuranbo_yena/#analysis-1) · [논문과 검산 자료](https://app.jehyunlee.dev/sakuranbo_yena/#r3-files)

새 기준은 [大塚 愛 공식 채널의 한국어 자막 영상](https://www.youtube.com/watch?v=6lUYrizFolE)입니다. 구판과 공유하는 음악 위치는 새 영상에서 약 4.276ms 뒤에 나타납니다. 새 파일의 끝에 남는 약 1.110초를 곡 전체 시간 차로 쓰지 않았습니다. 음향 지표와 음소 시각 후보는 새 음원에서 다시 계산했습니다.

가사 기호와 모음핵 수는 바뀌지 않았습니다. 일본어 960슬롯 가운데 284개에 시각 후보가 있었습니다. 새 원곡 강도 피크 344개 중 ±90ms 이내에 최예나·리례·왕보라와 각각 153·127·145개가 대응했습니다. 모든 번안에 시작 후보가 있는 38곳 중 양측 변화점 근거가 세 번안 모두에 있는 곳은 #14 제목어의 첫 /s/(83.252초) 한 곳입니다. 미정은 0이 아니며 가창자의 발음 능력이나 청취 선호를 평가하지 않았습니다. 논문 34쪽, 그림 8개·표 19개.

[시간축 검산 ZIP](https://app.jehyunlee.dev/sakuranbo_yena/assets/clock-evidence.zip) · [전곡 음소 CSV](https://app.jehyunlee.dev/sakuranbo_yena/assets/r2-phones.csv) · [3종 비교 엑셀](https://app.jehyunlee.dev/sakuranbo_yena/assets/r3-comparison.xlsx)

## 재생과 공개 자료

- 공개판은 공식 YouTube 플레이어만 사용합니다. 게시자가 삽입을 제한하면 같은 영상의 해당 시각을 YouTube에서 여는 링크를 제공합니다.
- 로컬 파일 선택·자동 전환·녹음 라이브러리·네이티브 미디어 재생은 없습니다. 개인 음원이나 영상을 이 저장소에 추가하지 마세요.
- 논문과 측정표, 재현 자료에는 영상·음원이 없습니다. 측정하지 못한 값은 0이 아닙니다. 연구 코드·글꼴·인용 자료의 이용 조건은 각 파일에 포함된 안내를 따릅니다.

## 배포

별도 서버나 API 키가 없는 정적 사이트입니다. `jehyunlee/apps`의 GitHub Pages가 이 저장소의 고정 커밋에서 `index.html`과 `assets/`를 배포합니다.
