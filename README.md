<div align="center">

<img src="mascot.png" width="140" alt="워드 페이지 캡처 마스코트" />

# 워드 페이지 캡처

### 출력 안 되는 워드, 한 장씩 사진으로 찍어드려요 📸

설치 필요 없음 · 완전 무료 · Windows 10/11

**[⬇️ 다운로드 (무료)](https://github.com/SaintEvilKim/word-page-shot/releases/latest/download/word-page-shot.zip)**

**백신 확인 중입니다.** 2026년 12월 31일 바이러스토탈 검사에서 결과를 낸 백신 67개 중 4개(Microsoft, Arctic Wolf, Bkav, SecureAge)가 워드 페이지 캡처 실행 파일을 악성으로 표시했습니다.<br>
잘못 잡은 것인지 확인하고 있으니, 검사 결과를 보고 받을지 정해 주세요. 결과가 나오면 이곳에 적고, 필요하면 고친 버전으로 바꾸겠습니다. [검사 결과](https://www.virustotal.com/gui/file/59c8e76b06d5673959b0884d20fca08ffbbf68ba43a3d99d847cc63023bdd665)

**Antivirus check in progress.** On December 31, 2026, 4 of the 67 antivirus engines that returned a result on VirusTotal (Microsoft, Arctic Wolf, Bkav, SecureAge) flagged the Word Page Shot executable as malicious.<br>
We are checking whether this is a false positive. Please look at the scan result before deciding to download. We will post the outcome here and replace the file if needed. [Scan result](https://www.virustotal.com/gui/file/59c8e76b06d5673959b0884d20fca08ffbbf68ba43a3d99d847cc63023bdd665)

<br/>

<img src="app.png" width="380" alt="앱 화면" />

</div>

---

## 이게 뭐예요?

Word 문서가 **인쇄도 안 되고, PDF로도 못 바꿀 때**, 각 페이지를 그대로 깨끗한 이미지(PNG)로 저장해 주는 작은 윈도우 프로그램이에요.

- 📄 **파일을 열지 않아요** — 이미 Word에서 열어 둔 문서에 그대로 붙어서 캡처해요. 원본은 건드리지 않아요.
- 🖼️ **PDF 변환·인쇄 없이** — 보이는 페이지를 그대로 이미지로 떠요.
- 📂 **바탕화면에 자동 저장** — 문서 이름으로 폴더를 만들어 한 장씩 번호대로 저장하고, 끝나면 폴더를 열어줘요.

## 쓰는 법

1. 캡처할 문서를 **Word에서 열어요.**
2. `워드페이지캡처.exe`를 **더블클릭**해요. (문서를 자동으로 찾아요)
3. **찍어줘!** 버튼을 눌러요. 끝!

## 다운로드할 때 참고하세요

- Microsoft Word가 설치된 Windows에서 동작해요.

## 왜 만들었나요?

283쪽짜리 워드 파일이 인쇄가 안 되는데, 보안 정책 때문에 PDF 변환까지 막혀 있었어요. "그럼 화면이라도 한 장씩 찍자"에서 시작해, AI와 같이 만들었습니다. 저는 기계를 다루던 사람이고, 지금은 AI로 필요한 걸 직접 만들어 보고 있어요. 그 과정의 한 조각이에요.

> 🔧 **기계쟁이의 AI 성장기**

## 만든 방식

Python으로 만들고, Word 창 자체를 `PrintWindow`로 떠서 다른 창이 위에 겹쳐 있어도 문서만 깨끗하게 나오도록 했어요. 화면 겉모습은 customtkinter로 꾸몄습니다.

## 저작권 · 라이선스

**저작권 © 2026 Jihyun Kim (김지현). All rights reserved. / 모든 권리 보유.**

이 프로그램과 마스코트·디자인·페이지의 저작권은 전부 제작자에게 있습니다.

- ✅ **허용**: 개인 용도는 물론 회사 업무에도 무료로 쓰셔도 됩니다.
- ⛔ **금지**: 저작권자의 사전 서면 동의 없이 복제·재배포·재업로드·판매·수정, 마스코트/디자인 도용을 금지합니다.

포함된 오픈소스 부품에는 각자의 라이선스가 적용됩니다. [제3자 고지](THIRD_PARTY_NOTICES.md)에 목록과 원문이 있습니다.

자세한 내용은 [LICENSE](LICENSE) 파일을 참고하세요. 이용 허락이 필요하면 GitHub [@SaintEvilKim](https://github.com/SaintEvilKim)으로 문의하세요.
