# Date & Time Calculation

날짜 계산(요일, 기간, D-Day, 윤년, 월말, 영업일)은 암산하지 않고 Bash 또는 Python 으로 한다. LLM 은 날짜 산술에서 자주 틀린다. 이미 주어진 날짜를 옮겨 적는 것은 계산이 아니다.
macOS `date` 는 BSD 문법이다: `date -j -f '%Y-%m-%d' '2026-03-15' '+%A'`(요일), `date -j -v+30d '+%Y-%m-%d %A'`(30일 후).
