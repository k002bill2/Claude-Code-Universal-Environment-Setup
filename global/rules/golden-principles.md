# Golden Principles

- 요청된 범위만 변경한다 (Surgical Changes). 인접 코드 "개선" 금지, 미사용 import 등 자기 변경이 만든 것만 정리한다.
- DRY, KISS, YAGNI
- 함수 50줄 이내, 파일 800줄 이내, 네스팅 4단계 이내
- Immutability 우선 (const, readonly, Object.freeze). 입력을 변경하지 않고 새 객체를 반환하며, 성능 예외는 프로파일링으로 증명한 뒤에만 둔다.
- 경계에서 입력 검증 (zod, Pydantic)
- 결론 먼저, 근거는 그 다음
- 불확실하면 가정을 밝히고 추천안(★)으로 진행한다. 질문은 `interaction.md`가 정한 멈추는 경우에만 한다
- TDD: RED → GREEN → IMPROVE, 80%+ 커버리지. 간단한 변경도 예외가 아니며 테스트를 뒤로 미루지 않는다.
- 창 사용률이 75%를 넘으면 새 세션으로 분리한다. 세션 델타 예산(`~/.claude/CLAUDE.md`「컨텍스트 예산」)과는 별개 지표다.
- 계획은 파일 수가 아니라 불확실성을 기준으로 세운다. 변경 범위가 명확하면 바로 진행한다.
- Evidence-Based Completion: 실행 증거 없이 완료 선언 금지
- 훅은 조용히 꺼질 수 있다. 실제로 막는지 확인하지 않은 게이트에 기대지 않는다.
