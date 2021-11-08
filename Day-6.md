## TIL 
### 자바 
- 거듭제곱: Math.pow(밑, 지수)
- 최대값, 최소값: Math.max(num, num), Math.min(num, num)

### Intelli J
- 디버깅을 하다가 input을 해야하는 경우 또는 출력을 확인해야하는 경우 console창을 클릭하면 입출력을 확인 할 수 있다


## Daily 회고 
- 오늘은 6시전까지 미션을 구현하지 못했는데 잠시 낮잠을 자고 일어나니 후다닥 미션구현에 성공하였다! 역시 안되는 것은 오래 잡고 있는 것보다 잠시 휴식을 취하며 머리식히는게 생산적인 것 같다. 
- 자바에서 여전히 type 지정에 어려움을 겪고 있다. 이전까지는 char과 String의 혼선이었는데 오늘은 int와 double의 혼선이었다. 오늘은 모두 double로 지정했다가 출력할때 int로 변환하는 방법으로 해결하였다!
- scanner.close();를 언제 작성하는지 모르겠다. 각 메소드 끝날때 입력해주었더니 `Exception in thread "main" java.util.NoSuchElementException` 발생!  
 결국 scanner.close();를 삭제하였다. 내일 peer review에서 물어봐야겠다.