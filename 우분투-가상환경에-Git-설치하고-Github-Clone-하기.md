## Git 설치
1. git 설치 명령어 입력
```shell
sudo apt install git
```
2. 사용자 정보 설정
```shell
git config --global user.name [github 닉네임]
git config --global user.mail [github 이메일]
```

3. 설치 버전 및 사용자 정보 확인
```shell
git --version     // 1.에서 설치한 git version
git config --list // 2.에서 설정한 사용자 정보
```


## Github Clone 하기
1.  프로젝트 폴더를 저장할 위치에 초기화
```shell
git init
```
2. clone 진행
```shell
git clone [github repository 주소]
```
### `[github repository 주소]` 확인 방법
<img width="719" alt="스크린샷 2024-11-11 오후 1 33 45" src="https://github.com/user-attachments/assets/1b54e0d6-55ce-44b2-980b-720d47b29157">

참조 : https://vegedev.tistory.com/17