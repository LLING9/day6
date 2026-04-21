# 교훈 기록 (Lessons Learned)

개발 중 발견한 교훈. /wrap 세션에서 기록됩니다.
반복되는 패턴은 CLAUDE.md "하지 않는 것" 섹션으로 승급됩니다.

## 스킬 설계

### 파이프라인 스킬은 단계별로 분리할수록 수정 유연성이 생긴다 #strategy #workflow
/card-write를 별도 단계로 두면 카피를 검토·수정한 뒤 HTML을 생성할 수 있다.
/card-make 하나에 합치면 빠르지만 카피 수정 여지가 없어진다.

### playground 스킬은 인자로 목적을 전달해야 한다 #coding #skills
인자 없이 `/playground:playground`를 호출하면 어떤 플레이그라운드를 원하는지 파악이 안 된다.
호출 시 목적을 인자로 넘기거나 (예: `/playground:playground 파이프라인 시각화`), AskUserQuestion으로 먼저 파악한다.
