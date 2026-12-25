205. 유닉스 시스템에서 실행중인 프로세스별 CPU 점유율, 메모리 점유율, 시스템 부하율 등에 대한 전반적인 모니터링이 가능한 명령어는?
	1. df
	2. iostat
	3. netstat
	4. top

df: 현재 사용 중인 디스크 사용량 확인
iostat: CPU 및 디스크 입출력 정보
netstat: 네트워크 연결 상태, 라우팅 테이블 확인
top: 프로세스들의 정보(메모리 사용률, CPU 사용률, 상태정보 등) 확인

210. Unix는 입력된 패스워드가 시스템에 등록된 패스워드인지 확인하는 등의 고전적인 보호기능 외에도 최근에 패스워드 파일 내 엔트리 필드 수를 늘리고 해시값을 공격자의 눈으로부터 감추기 위하여 (   )을 사용하고 있다. (   )안에 들어갈 내용은?
	1. 해시 암호화 패스워드 파일
	2. 섀도우(shadow) 패스워드 파일
	3. 익명(anonymity) 패스워드 파일
	4. PAM(Pluggable Authentication Modules) 패스워드 파일

섀도우(shadow) 패스워드 파일: `/etc/passwd` 파일에 저장되던 비밀번호를 해싱해서 `/etc/shadow`
파일에 저장
PAM(Pluggable Authentication Modules) ~~패스워드 파일~~: 다양한 인증 모듈을 추가하며 사용할 수 있는 인증 프레임워크

232. 다음 중 유닉스 시스템의 로그 분석에 사용되는 파일이 담고있는 내용으로 옳지 않은 것은?
	1. utmp: 성공한 로그인, 로그아웃한 정보 기록
	2. btmp: 5번 이상 로그인에 실패했을 경우에 로그인 실패 정보 기록
	3. lastlog: 사용자별로 가장 마지막에 로그인한 시간과 접속 IP, tty 등에 대한 정보 기록
	4. pacct: 사용자가 로그인한 후부터 로그아웃할 때까지의 입력한 명령과 시간, 작동된 tty 등에 대한 정보 기록

utmp: 현재 로그인한 사용자 정보, 명령어 w, who, whodo, users, finger, ...
wtmp: 사용자 로그인·로그아웃 시간, 세션 지속 시간, 시스템 종료·시작 시간, 명령어 last
btmp(Linux), loginlog(Solaris): 로그인 실패 기록, loginlog(Solaris)는 5회 이상 실패 시 기록, 명령어 lastb
paact: 로그인 후부터 로그아웃할 때까지의 명령 등, 명령어 lastcomm, acctcom


747. 윈도우 시스템 인증 구서어요소에서 모든 계정의 로그인에 대한 검증을 하고, 비밀번호 변경을 처리하며 자원 접근토큰을 생성하는 것은?
	1. LSA(Local Security Authority)
	2. SAM(Security Account Manager)
	3. SRM(Security Reference Monitor)
	4. NTLM(NT LAN Manager)

LSA(Local Security Authority): 모든 계정(로컬, 도메인)의 로그인에 대해 검증, 비밀번호 변경 처리, 토큰 생성
SAM(Security Account Manager): 로컬 계정 정보 저장한 DB
SRM(Security Reference Monitor): 토큰으로 인가
NTLM(NT LAN Manager): 시도/응답(Challenge & Response) 인증 프로토콜

로컬 계정인 경우: LSA가 SAM에서 비밀번호 조회해서 인증(NTLM)
도메인 계정인 경우: LSA가 도메인 컨트롤러에 요청 -> 도메인 컨트롤러는 AD(Active Directory)에서 비밀번호 조회해서 인증(Kerberos)