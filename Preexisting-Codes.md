##NNAPI
- 오픈소스가 아니어서 코드 확인 불가
***
##ArmNN HAL
- AndroidNN의 모델을 ArmNN의 INetwork 오브젝트로 변환해주는 역할
- GPU,CPU / 필요한 operation의 정보를 받아서 저장
- RequestThread에 계산이 필요한 모델들을 추가, 이후 스레드의 Msg들은 ExecuteGraph() 함수에 의하여 계산. 이 때 네트워크를 포함시킴.

***
##ArmNN
***