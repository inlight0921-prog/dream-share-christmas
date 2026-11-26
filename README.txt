DREAM & SHARE 카카오톡 미리보기 초대장

포함 파일
1. index.html - 초대장 웹페이지 및 카카오톡 미리보기(OG) 설정
2. og-image.jpg - 카카오톡 미리보기 대표 이미지(1200 x 630)
3. README.txt - 설치 안내

배포 방법
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. index.html과 og-image.jpg 두 파일을 저장소 최상위에 올립니다.
3. 저장소 Settings > Pages에서 배포를 켭니다.
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Save
4. 공개된 주소를 확인합니다. 예: https://계정명.github.io/저장소이름/
5. index.html에서 YOUR-GITHUB-USERNAME와 YOUR-REPOSITORY를 실제 계정명/저장소 이름으로 바꿉니다.
   다음 네 항목의 주소가 실제 주소여야 합니다.
   - canonical
   - og:url
   - og:image
   - twitter:image
6. 변경 내용을 저장하고 다시 배포합니다.
7. 카카오톡 링크 미리보기 캐시를 갱신한 뒤 새 주소를 공유합니다.

기존 신청 페이지 연결
초대장 안의 '참석 및 후원 신청하기' 버튼은 기존 Google Apps Script 주소로 연결되어 있습니다.
기존 신청 폼, Code.gs, 스프레드시트는 변경하지 않습니다.

주의
카카오톡 미리보기는 공개된 HTTPS 주소의 OG 정보를 카카오톡이 읽어야 표시됩니다.
주소를 배포한 뒤 실제 카카오톡에서 확인해야 최종 완료입니다.
