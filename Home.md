ex01.py  

-> 코드    
```````````````````````````````````````````````      
print("Hello world!")  
print("Hello Again")  
print("I like typing this.")  
print("This is fun.")  
print('Yay! Printing.')  
print("I'd much rather you 'not'.")  
print('I "said" do not touch this.')  
```````````````````````````````````````````````
-> cmd 실행 
`````````````````````````````````   
Hello world!  
Hello Again  
I like typing this.  
This is fun.  
Yay! Printing.  
I'd much rather you 'not'.  
I "said" do not touch this.    
````````````````````````````````  
-> 알 수 있는 것  
  - 큰 따옴표 " ", 작은 따옴표 ' ' 안의 문자열 그대로 출력됨  


ex02.py  
-> 코드  
'# 주석, 나중에 프로그램을 읽을 수 있도록 도와줍니다.'  
# 파이썬에서 # 뒤에 쓰인 것은 무엇이든 무시됩니다.  
print("이렇게 코드를 쓸 수 있습니다.") # 그리고 주석 뒤는 무시됩니다.  
# 주석은 코드 일부를 주석 처리해 '비활성화'할 때도 사용할 수 있습니다.  
# print("실행되지 않습니다.")  
print("실행됩니다.")  

-> cmd 실행  
이렇게 코드를 쓸 수 있습니다.  
실행됩니다.  

-> 알 수 있는 것  
'# 뒤는 모두 무시된다. 주석을 달 때 이용한다.'

````````````````````````````````````````````````````````````````````````````````
ex03.py
->코드
print("닭을 세어 봅시다.")

print("암탉", 25+30/6)
print("수탉", 100-25*3%4)

print("이제 달걀도 세어 봅시다.")

print(3+2+1-5+4%2-1/4+6)

print("3+2<5-7는 참인가요?")

print(3+2<5-7)

print("3+2는 얼마죠?", 3+2)
print("5-7은 얼마죠?", 5-7)

print("아하 이게 False인 이유네요.")

print("더 해볼까요.")

print("더 큰가요?", 5 > -2)
print("더 크거나 같나요?", 5 >= -2)
print("더 작거나 같나요?", 5 <= -2)

-> cmd 실행
닭을 세어 봅시다.
암탉 30.0
수탉 97
이제 달걀도 세어 봅시다.
6.75
3+2<5-7는 참인가요?
False
3+2는 얼마죠? 5
5-7은 얼마죠? -2
아하 이게 False인 이유네요.
더 해볼까요.
더 큰가요? True
더 크거나 같나요? True
더 작거나 같나요? False

-> 알 수 있는 것
  - 연산 방법 >> 덧셈 : +   뺄셈 : -  나눗셈 : /    
            나눈 나머지 : %  [ex) 5 % 2 ->> 5를 2로 나눈 나머지를 의미한다. 즉, 1]
  - print( 3+2 < 5-7 ) 실행시 부등호의 참거짓 판별하여 True나 False의 형태로 나타낸다. 이 경우에는 False.  


ex04_py
-> 코드
cars = 100
space_in_a_car = 4.0
drivers = 30
passengers = 90
cars_not_driven = cars - drivers
cars_driven = drivers
carpool_capacity = cars_driven*space_in_a_car
average_passengers_per_car = passengers / cars_driven


print("자동차", cars, "대가 있습니다.")
print("운전자는", drivers, "명 뿐입니다.")
print("오늘은 빈 차가", cars_not_driven, "대일 것입니다.")
print("오늘은", carpool_capacity, "명을 태울 수 있습니다.")
print("함께 탈 사람은", passengers, "명 있습니다.")
print("차마다", average_passengers_per_car, "명 정도씩 타야 합니다.")

-> cmd 실행
자동차 100 대가 있습니다.
운전자는 30 명 뿐입니다.
오늘은 빈 차가 70 대일 것입니다.
오늘은 120.0 명을 태울 수 있습니다.
함께 탈 사람은 90 명 있습니다.
차마다 3.0 명 정도씩 타야 합니다.

-> 알 수 있는 것  
  - 변수를 만들때는 = 을 사용 [ex)
