코드가 있는 github link : https://github.com/thisisjungeun/adv-sys-programming

내가 구현한 프로그램은 채팅 프로그램인데 클라이언트에서 보내준 각각 다른 파일을 서버에서 합치고 그걸 다시 서버에서 합쳐서 각 클라이언트로 보내어 각 클라이언트가 모두 똑같은 파일을 가질 수 있게 하는 프로그램이다. 여러 개의 클라이언트가 모두 남김 없이 한 줄씩 파일 내용을 보냈는지, 클라이언트에서 파일을 모두 받았는지 혹은 전송했는지 확인하는 과정에서 특수문자를 주고 받도록 하였다. 이 프로그램에서 blocking mode를 사용하는 것 보다는 non-blocking mode를 사용하는 것이 훨씬 효율적이어서 일부러 non-blocking mode를 사용하였다.

◈클라이언트와 서버의 통신 구조
대부분의 컴퓨터 네느워크 프로그램은 클라이언트-서버 모델로 구현이 된다. 서버는 말 그래로 서비를 제공하는 장비를 말하는 것이고 서버로부터 서비스를 받는 장비를 클라이언트라 한다. 하나의 서버는 다수의 클라이언트의 요청을 할 수 있다. 컴퓨터 네트워크의 역할은 네트워크에 접속된 임의의 클라이언트가 임의의 서버와 연결될 수 있도록 하는 것이다. 서버의 인터넷의 핵심 권력요소인 정보를 독점적으로 처리해야 하기 때문에, 일반적으로 강력한 컴퓨팅 파워와 거대한 저장공간을 필요로 한다.

![서버 -클라이언트 통신 모델](https://drive.google.com/drive/folders/0BxTIhsExsGYpMXlLREtHZmduejg)

◈소켓
인터넷에서 정보를 주고 받는 것은 매우 복잡한 매커니즘인데 이를 단순화하기 위해서 OS17 계층을 만들고 이걸 또 단순화 시켜서 만든 것이 TCP/IP4 계층을 만든 것이다. 애플리케이션 개발에 이것이 쓰이고 있긴 하지만 이것 역시도 복잡하다 여겨서 만든 것이 소켓이다. 소켓은 몇 개의 간단한 함수로 인터넷 애플리케이션을 만들 수 있도록 도와주는 함수 모음이다. 그 중 소켓 함수 구현으로 주요 사용되는 것이 바로 BSD 소켓이다. 소켓은 인터넷 연결, 종료, 데이터 전송, 주소 변환 등과 관련된 주요 함수들을 제공한다. 소켓은 운영체제에서 관리하는 객체로 소프트웨어를 인터넷에 연결해주는 접점 역할을 해서 인터넷으로부터 전송된 데이터를 읽는다.

◈Blocking Mode/Non-blocking Mode
 ▶Blocking : I/O 작업은 유저레벨에서 직접 수행할 수 없다. 실제 I/O를 수행하는 것은 커널레벨에서만 가능하다. 따라서 유저 프로세스(또는 Thread)는 커널에게 I/O를 요청해야 한다. I/O에서 블로킹 형태의 작업은 유저 프로세스가 커널에게 I/O를 요청하는 함수를 호출하고, 커널이 작업을 완료하면 함수가 작업 결과를 반환한다. I/O 작업이 진행되는 동안 유저 프로세스는 자신의 작업을 중단한채 대기해야한다. I/O 작업이 CPU 자원을 쓰지 않아 리소스 낭비가 심하다고 알려져있다. 이런 경우에 여러 클라이언트가 접속하는 서버를 Blocking 방식으로 구현한다고 가정하면 I/O 작업이 Blocking 방식으로 구현되고 하나의 클라이언트가 하나의 I/O 작업을 진행하면 해당 쓰레드가 진행하는 작업을 중지하게 된다. 따라서 다른 클라이언트의 작업을 방해를 안 하려면 클라이언트 별로 쓰레드를 또 별도로 만들어주어 연결시켜 주어야 한다. 이렇게 되면 쓰레드의 수는 접속자 수가 늘어날 때마다 기하급수적으로 증가할 것이다. 쓰레드의 수가 많으면 CPU의 context-switch가 증가하고 그 비용 또한 많아서 그 비용에 비해 훨씬 비효율적으로 동작하는 꼴이 되고 말 것이다.

![blocking mode](https://drive.google.com/drive/folders/0BxTIhsExsGYpMXlLREtHZmduejg)

 ▶Non-Blocking : Blocking 방식의 이런 비효율성을 극복하고자 만들어진 것이 바로 Non-blocking 방식이다. Non blocking 방식은 Blocking 방식과 다르게 I/O 작업을 진행하는 동안 유저 프로세스의 작업을 중단시키지 않는다. 유저 프로세스가 커널에게 I/O를 요청하는 함수를 호출하면 함수는 I/O를 요청하고 다음 진행상황과는 상관 없이 바로 결과를 반환한다. 성공이던 부분 성공이던 실패던 상관 없다. 표면적으로는 에러 리턴이다. 따라서 오랜 시간 중지하지 않고도 I/O 처리를 수행할 수 있다.

![non-blocking mode](https://drive.google.com/drive/folders/0BxTIhsExsGYpMXlLREtHZmduejg)

 ▶Non-Blocking Mode로 변경하는 방법
`int flag;
 flag = fcntl(sock_fd, F_GETFL, 0);
 fcntl(sock_fd, F_SETFL, flag | O_NONBLOCK);`

◈프로그램에서의 서버와 클라이언트의 동작(원래 하려고 했던 것)
 ▶서버 : 20개의 클라이언트와 연결될 때 까지 기다렸다가 모두 연결되면 $를 보낸다. 그리고 20개의 클라이언트에서 한 줄씩 받아서 하나의 큰 파일에 붙임. 20개의 클라이언트에 있는 각각의 파일이 다 읽을게 없으면 각자의 클라이언트가 @를 서버로 보냄. 모든 클라이언트 들에게서 @를 받으면 합쳐진 하나의 파일을 클라이언트에게 각각 보냄. 다 보내면 모든 클라이언트에 %를 각각 보냄.
  ※그러나 현실은 한 줄씩 붙이는 것도 아닌 하나의 파일을 붙이고 나서 또 다른 하나를 붙이는 것 마저 실패함.

▷launch_server에서 client 여러 개 받는 부분
`for (j = 0; j < nfds; j++) {
            if (events[j].data.fd == serverSock) { 
		if ((acceptedSock[num_accepted++] = accept(serverSock, (struct sockaddr*)&Addr, &AddrSize)) == -1) {	
		    ret = -1;
		    fprintf(stderr, "accept");
		    exit(EXIT_FAILURE);
		}

		ev.events = EPOLLIN | EPOLLET;
		ev.data.fd = acceptedSock[num_accepted-1];

		if (epoll_ctl(epollfd, EPOLL_CTL_ADD, acceptedSock[num_accepted - 1], &ev) == -1) {
			fprintf(stderr, "epoll_ctl");
			exit(EXIT_FAILURE);
		}
		printf("[SERVER] Connected to %s\n", inet_ntoa(*(struct in_addr*)&Addr.sin_addr));
	   }
`

 ▶클라이언트 : 서버에 먼저 연결을 하고 송신할 파일과 수신 데이터 저장할 파일을 open한다. 서버로부터 $를 받을 때까지 기다린다. 송신이 가능하면 송신할 파일의 Text 데이터를 한 줄 읽어 송신하고 더 이상 보낼게 없으면 @를 보낸다. 수신이 가능하면 수신된 메세지를 읽어서 수신 데이터 파일에 저장한다. 서버로부터 %를 받으면 종료한다. 이 결과로 각 클라이언트는 똑같은 파일을 다 가지고 있게 된다.
  ※그러나 현실은 연결하고 서버에 쓰는 거랑 클라이언트에 쓰는 거랑 동시에 출력이 되는 거 까지 테스트는 되었던 거 같은데 pthread로 프로세스 구현하기 시작했을 때부터 난관에 부딪혔음.(launch_client 부분과 launch_chat 부분)

▷launch_client에서 독립적인 클라이언트 구현하던 부분.
`serverSock = socket(PF_INET, SOCK_STREAM, 0);

    serverAddr.sin_family = AF_INET;
    serverAddr.sin_addr.s_addr = inet_addr(IP);
    serverAddr.sin_port = htons(PORT);

    if (connect(serverSock, (struct sockaddr*)&serverAddr, sizeof(serverAddr))) {
	fprintf(stderr, "connect error\n");
	return 1;
    }

    for (i = 0; i < 20; i++) 
	pthread_create(&clientThread[i], NULL,(void*) launch_chat(file_num[i]),(void*)serverSock);
    

    for (i = 0; i < 20; i++) 
	pthread_join(clientThread[i], &thread_return);
`

◈내가 했던 시도들과 성공했던 지점 및 나름의 결론
처음에 서버 하나 클라이언트 하나로 글들을 자유롭게 주고 받는 것까지 하고 난 후 laucnch_server 함수를 다시 고쳐서 여러 클라이언트가 하나의 서버에 동시 접속해서 글을 자유롭게 주고 받는 것까지 했었음. 그러나 그 다음 pthread를 이용한 멀티스레드 프로그램을 구현하는 과정에서 각각의 클라이언트를 구분할 수 있고 그 구분된 클라이언트가 한 줄씩 메세지(파일 한 line)을 보내는 것을 구현하는 과정에서 실패함. BSD 프로그래밍을 처음 하는 거지만 여러 클라이언트와의 동시 접속 통신부터는 정말 매일 매일, 많은 연습과 공부가 필요하다는 것을 깨달았음. 멀티스레드 프로그램 부분도 마찬가지.






