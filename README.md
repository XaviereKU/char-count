# xaviereku-char-count

신청서를 쓰는 사람이 글을 글자 수 제한에 맞게 줄일 때 씁니다.

AI가 눈으로 어림한 글자 수는 자주 틀립니다. 이 플러그인은 줄인 글을 코드로 세고, 제한에 맞을 때까지 고칩니다.

## 필요한 프로그램

- **Python 3**: 스킬이 글자 수를 셀 때 씁니다.
- **[uv](https://docs.astral.sh/uv/)**: MCP 서버를 실행합니다. Python 3.11 이상이 필요하고, 처음 실행할 때 필요한 패키지를 내려받으므로 인터넷 연결이 필요합니다.

## 설치

Claude Code에서 차례로 입력합니다.

```
/plugin marketplace add XaviereKU/char-count
/plugin install xaviereku-char-count@xaviereku-market
/reload-plugins
```

## 사용

글이 있는 폴더에서 Claude Code를 열고 평소처럼 말합니다.

- `자기소개.txt 300자로 줄여줘`
- `지원동기.txt 500자 이내로 맞춰줘`
- `이 글 몇 자야?`

스킬을 직접 부를 수도 있습니다.

```
/xaviereku-char-count:fit-length 자기소개.txt 300자로 줄여줘
```

줄인 글은 `자기소개_300자.txt`처럼 새 파일로 저장하고, 원본은 고치지 않습니다. 원본에 없는 경력이나 숫자는 넣지 않도록 되어 있지만, 제출하기 전에 직접 한 번 읽어 보세요.

## 들어 있는 것

| 종류 | 이름 | 하는 일 |
|---|---|---|
| 스킬 | `fit-length` | 글을 줄이고, 센 글자 수가 제한의 90~100%에 들 때까지 고칩니다. |
| MCP 서버 | `char-count` (`count_chars` 도구) | 공백 포함·공백 제외 글자 수를 세어 줍니다. |
| 훅 | `Stop`, `Notification` | Claude가 답을 마쳤을 때와 확인이 필요할 때 알림을 띄웁니다. (Windows, macOS) |

## 글자 수를 세는 기준

- 한글은 완성된 글자 하나를 한 자로 셉니다. macOS에서 자모가 나뉘어 저장된 글도 같습니다.
- 띄어쓰기와 줄바꿈도 각각 한 자로 셉니다.
- 스킬은 공백 포함과 공백 제외 글자 수를 함께 알려 줍니다. 따로 말하지 않으면 공백 포함 글자 수를 제한에 맞춥니다.
- 스킬은 글 맨 앞뒤의 공백과 빈 줄을 세지 않습니다. MCP 서버는 앞뒤 공백도 세므로 공백 포함 숫자가 조금 다를 수 있습니다.
- 바이트 수는 세지 않습니다.

신청서마다 기준이 다를 수 있으니, 제출하는 곳의 글자 수 표시도 확인하세요.

## 알아 둘 점

- 알림 훅은 설치하면 모든 폴더에서 작동합니다. 비슷한 알림 훅이 있는 다른 플러그인과 함께 쓰면 알림이 두 번 뜰 수 있습니다.
- 글자 수는 이 컴퓨터에서 셉니다. 스크립트, MCP 서버, 훅은 글을 외부로 보내거나 따로 저장하지 않습니다. 다만 Claude가 읽은 글은 평소 대화와 똑같이 Claude에 전달됩니다.

## 제거

```
/plugin uninstall xaviereku-char-count@xaviereku-market
/plugin marketplace remove xaviereku-market
```

## 라이선스

[MIT](LICENSE)
