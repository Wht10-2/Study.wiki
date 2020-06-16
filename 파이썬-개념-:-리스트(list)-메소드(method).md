# 파이썬 개념 : 리스트(list) 메소드(method)

- 리스트(list) 메소드(method) : append, extend, insert, pop, del, remove, clear, index, count, reverse, sort, copy / ex) list.append(요소)

- 추가
    - append : 요소 1개, 끝에만 추가, 리스트 넣으면 중첩 처리 / list.append(요소), list.append([요소, 요소]) # 메서드를 호출한 리스트가 변경되며 새 리스트는 생성되지 않음
    - extend : 요소 여러개, 끝에만 추가 / list.extend([요소, 요소])
    - insert : 요소 1개, 중간에 첨가 / list.insert(index, 요소)
    - list[index or slice] : 요소 여러개, 중간 첨가 가능 / list[1:1] = [요소, 요소] # 인덱스 같은 자리(기존 리스트 변경 없이 중간 추가), 슬라이스로 끝자리 신규 추가 가능 >>> a[len(a):] = [500, 600]

- 삭제
    - pop : 요소 1개, 인덱스 지정은 중간 가능, 미지정 끝 인덱스, 삭제 값 반환 가능 / list.pop(index), list.pop()
    - del list[index or slice] : 요소 여러개, 중간(전체) 삭제 가능, 삭제 값 반환 불가 / del list[0], del list[2:5], del list[:](전체)
    - remove : 요소 1개, 인덱스 아닌 값으로 삭제, 중간 삭제 가능, 삭제 값 반환 불가 / list.remove(요소)
    - clear : 모든 요소 삭제 / list.clear() == del list[:]
    
- 특정 값 구하기
    - index : 값(요소)으로 인덱스 구하기, 같은 값이 여러 개일 경우 가장 작은 인덱스로 구함, 인덱스 값 반환 가능 / list.index(요소)
    - count : 리스트에서 특정 값(요소)의 개수를 구함, 개수 값 반환 가능 / list.count(요소)

리스트 나타내기
    - reverse : 처음 정해진 리스트 순서를 반대로 뒤집는다, 해당 리스트를 바꿀 뿐 새로운 리스트를 만들진 않음, 반환 불가 / list.reverse()
    - sort : 리스트의 요소를 오름(내림)차순 정렬
        - sort() or sort(reverse=False) : 오름차순, 작은 값부터 큰 값으로
        - sort(reverse=True) : 내림차순, 큰 값부터 작은 값으로
        # sort 메소드와 달리 sorted 함수는 정렬된 새 리스트를 생성함 / sorted(list, reverse=True)
              
- 복사
    - copy : 새로운 변수에 할당하는 것과 달리 모든 요소를 복사해 새로운 객체를 만듦 / b = a.copy()
        
- 참고 | 리스트가 비어 있는지 확인하기
    seq = []
    if (not) seq:               # 리스트에 요소가 있는지 확인
        print(seq[-1])    # 요소가 있을 때만 마지막 요소를 가져옴
    
- 참조 : Unit 22. 리스트와 튜플 응용하기(https://dojang.io/mod/page/view.php?id=2281)


'20.06.17(수)