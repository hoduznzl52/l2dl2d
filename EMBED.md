# 아트머그에 삽입하기

`pnpm build --base ./`로 만든 정적 파일 또는 배포용 ZIP의 `index.html`과 `assets/` 폴더를 구조 그대로 HTTPS 호스팅에 올리세요. **ZIP 주소가 아니라 배포된 페이지 주소**를 `src`에 넣고, `?embed=1`을 붙이면 iframe용 여백이 적용됩니다. 배포 호스트에서 아트머그를 상위 프레임으로 허용해야 합니다(`X-Frame-Options`, CSP `frame-ancestors` 설정 확인).

```html
<iframe
  src="https://배포-주소/?embed=1"
  title="호끼의 버튜버 일러스트 커미션"
  width="100%"
  height="1100"
  style="display:block; width:100%; max-width:1140px; margin:0 auto; border:0;"
  allow="clipboard-write"
></iframe>
```

- 프레임 높이 `1100`은 시작값입니다. 아트머그 편집기에서 높이를 바꿀 수 있다면 원하는 표시 영역에 맞춰 조정하세요. `scrolling="no"`는 추가하지 마세요. 좁은 화면과 FAQ를 펼쳤을 때에도 하단 콘텐츠까지 iframe 안에서 스크롤할 수 있습니다. 다른 도메인에 삽입하면 프레임 자체의 높이는 자동 조절되지 않습니다.
- 아트머그 또는 브라우저가 `clipboard-write`를 제한하면 견적 양식을 직접 선택해서 복사할 수 있습니다. 견적과 요청사항은 전송하거나 저장하지 않습니다.
- 포트폴리오 이미지와 협업 작가 카드는 프로젝트에 지정된 내용을 표시합니다. 화면에서 변경하는 설정 메뉴는 제공하지 않습니다.
- 견적 카드별 가격 설정은 선택한 항목의 합계에 즉시 반영됩니다. 화면에서 바꾼 가격은 저장되지 않습니다.
- 배포 기본값은 `src/App.tsx`에서 수정하세요. `pricing.broadcast`와 `pricing.commercial`의 `base`에는 반신, 전신 순서로 가격을, `extras`에는 이름과 금액을 넣습니다. 옵션에 `null`을 넣으면 별도 협의로 표시되고 합계에는 포함되지 않습니다.
- 협업 작가 배포 기본값은 `artistDefaults.broadcast`와 `artistDefaults.commercial`에 `name`, `url`, `src`로 지정할 수 있습니다.
- 이미지는 `src/assets`에 넣어 가져온 후 포트폴리오는 `works`의 개별 `src`를, 표정은 `expressions`의 개별 `src`를 설정하세요. FAQ는 `faqs`에서 편집할 수 있습니다.
- 상단 메뉴는 이 iframe 내부를 스크롤할 때 상단에 고정됩니다. iframe 전체가 아트머그 바깥 페이지의 스크롤로 움직일 때는 메뉴도 iframe과 함께 이동합니다.
- iframe과 모바일에서는 작품을 누르면 페이지를 이동하지 않고 포트폴리오 카드 안에서 가로 공간을 최대한 활용해 확대됩니다. 사진 오른쪽 위의 `2배 확대`를 누르면 화면을 밀어서 세부를 볼 수 있고, `전체 보기`로 원래 확대 화면으로 돌아옵니다.
- 페이지 로고와 기본 포트폴리오 이미지는 [호끼 아트머그 페이지](https://artmug.kr/index.php?channel=view&uid=53417)의 연결 페이지에서 가져왔습니다. 첫 작품은 직접 가져온 PNG를 사용합니다.
