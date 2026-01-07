# 📈 DRAM Price Monitor & Report Generator

> **실시간 DRAM 시장 가격 추적 및 데이터 분석 도구**
> 
> 이 프로젝트는 매시간 변동되는 DRAM 가격을 자동으로 수집하고, 사용자가 원하는 기간의 데이터를 전문적인 엑셀 리포트로 추출할 수 있도록 돕습니다.

---

## ✨ 핵심 기능 (Key Features)

- **실시간 가격 수집**: 매시간 `0~6분`, `30~36분` 사이의 데이터를 놓치지 않고 수집합니다.
- **엑셀 리포트**: 
  - 최근 30일 이내의 기간을 자유롭게 설정하여 추출 가능.
- **사용자 친화적 UI**: 다크 모드와 라이트 모드를 완벽하게 지원합니다.

---

## 🛠 기술 스택 (Tech Stack)

- **Frontend**: ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white)
- **Backend**: ![PHP](https://img.shields.io/badge/php-%23777BB1.svg?style=for-the-badge&logo=php&logoColor=white)
- **Library**: [ExcelJS](https://github.com/exceljs/exceljs) (Excel Logic)
### 🖥️ Development Environment
<p align="left">
  <img src="https://img.shields.io/badge/OS-Arch%20Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white" />
  <img src="https://img.shields.io/badge/Virtualization-Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" />
</p>

---

## 📝 엑셀 리포트 구성
1. **DRAM 가격 요약**: 현재가, 업데이트 일시, 기간 내 최저/최고가 요약.
2. **차트 데이터**: 시간 슬롯별(30분 단위) 가격 데이터 (그래프 생성용).

---

## 💡 기능 개선 및 오류 제보 (Feedback)

본 프로젝트의 개선을 위한 의견이나 버그 제보는 **GitHub Issues**를 이용해 주세요. 
여러분들의 피드백이 더 나은 서비스를 만듭니다!

1. 상단의 **[Issues]** 탭 선택
2. **[New Issue]** 버튼 클릭
3. 제목과 내용을 작성 후 제출 (스크린샷 첨부 권장)

---

## 🔗 관련 링크
- **서비스 URL**: https://dram.clsh.kr

---

## 💡 기능 추가 및 개선 예정.
1. 브랜드별 필터링 추가 [ 예시) 삼성전자, SK 하이닉스 등 ]
2. 각각 상세 제품별 필터링 추가 [ 예시) DDR4-2133, DDR-2666 등 ]
3. 우선 구매도 높은 순 정렬 및 목적에 맞게 세부 분류
4. ECC/REG 제품군 범주 분리 [ 현재는 목록에서 표시 안하는 형태로 제공 중 ]

---

Copyright © 2026. All rights reserved.
