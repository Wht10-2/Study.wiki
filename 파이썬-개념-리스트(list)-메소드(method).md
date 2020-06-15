# 파이썬 개념 리스트(list) 메소드(method)

- 리스트(list) 메소드(method) : append, extend, insert, pop, del, remove / ex) list.append(요소)

- 추가
    - append : 요소 1개, 끝에만 추가, 리스트 넣으면 중첩 처리 / list.append(요소), list.append([요소, 요소]) # 메서드를 호출한 리스트가 변경되며 새 리스트는 생성되지 않음
    - extend : 요소 여러개, 끝에만 추가 / list.extend([요소, 요소])
    - insert : 요소 1개, 중간에 첨가 / list.insert(index, 요소)
    - list[index or slice] : 요소 여러개, 중간 첨가 가능 / list[1:1] = [요소, 요소] # 인덱스 같은 자리

- 삭제
    - pop : 요소 1개, 인덱스 지정은 중간 가능, 미지정 끝 인덱스, 삭제 값 반환 가능 / list.pop(index), list.pop()
    - del list[index or slice] : 요소 여러개, 중간(전체) 삭제 가능, 삭제 값 반환 불가 / del list[0], del list[2:5], del list[:](전체)
    - remove : 요소 1개, 인덱스 아닌 값으로 삭제, 중간 삭제 가능, 삭제 값 반환 불가 / list.remove(요소)
    
- 참고 : Unit 22. 리스트와 튜플 응용하기(https://dojang.io/mod/page/view.php?id=2281)



'20.06.16(화)