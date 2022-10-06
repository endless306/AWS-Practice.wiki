
Best
1. Bastion은 VPN안 서브넷 안에 Instance 생성 
2. Instance에 공용IP 부여후 외부 ISP 통해서 터널링 셋업 (Bastion에 사설 IP도 가능)
2.1 터널링을 맺을 당시 bastion과 지점에 있는 장비간 터널링이 직접적으로 맺어지지 않으니
    aws에서 지점간 장비랑 연결할 수 있는 virtual gateway를 설치해서 터널링 연결
2.2 virtual gateway를 통해서 사설 접근으로 bastion에 접근할 수도 있습니다

3. bastion에서 대신 aws 내부에 s3 또는 다른 db서버에 접근할때는 사설통신
or
3. AWS Direct Connect 전용선을 이용한 VLAN 통신도 추천

유의사항
- bastion에서는 ssh 통신만 가능


