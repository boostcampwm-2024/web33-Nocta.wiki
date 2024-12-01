## DB 스키마

[DB스키마 작업](https://www.figma.com/board/eFZ2pDxSU6qux4IwbfREK4/Untitled?node-id=0-1&node-type=canvas&t=eKkMyZfNzRUZZduy-0)

---

![schema](https://github.com/user-attachments/assets/f7d95751-1834-4ed8-9fd9-ef07078ae773)

- **1차 수정**
    - Page에 head props 는 삭제.
    - editorCRDT도 id가 필요없다.
    - BlockCRDT에 currentCaret이 필요하다.
    - page와 workspace에도 직렬화/역직렬화 필요