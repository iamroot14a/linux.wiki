Welcome to the Iammroot 14 Team wiki!



* [Iamroot Study Log](https://github.com/iamroot14a/linux/wiki/Iamroot-Study-Log)
* [Iamroot Study를 위한 git(github) 사용법](#how-to-use-git-for-iamroot-study)
  * [PC에 git 설치 및 소스코드 받기](#get-git-and-source-code)
  * [Source driving 환경 구축하기](#configure-kernel-analysis-env)

# <a name="how-to-use-git-for-iamroot-study"></a>Iamroot Study를 위한 git(github) 사용법
## <a name="get-git-and-source-code"></a>PC에 git 설치 및 소스코드 받기
`이 블록은 linux terminal에서 명령을 실행하라는 의미입니다.`
1. git 실행파일 설치.

    `sudo apt-get install git`

2. 커널 소스 받기.

    `mkdir -p ~/work`\
    `cd ~/work/`\
    `git clone https://github.com/iamroot14a/linux.git`

## <a name="configure-kernel-analysis-env"></a>Source driving 환경 구축하기
Source driving 환경 설정에 필요한 cscope와 ctag를 빌드하기 위해 toolchain을 받습니다.

1. 툴체인 받기

    `sudo apt-get install bc`\
    `cd ~/work/`\
    `git clone https://github.com/raspberrypi/tools.git`

2. cross-compiler 경로 설정

    `vi ~/.bashrc`\
    아래의 내용을 입력합니다.\
    ```
    export ARCH=arm
    // host os가 64bit 인경우 아래 입력
    export PATH=${PATH}:~/work/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin
    // host os가 32bit 인경우 아래 입력
    export PATH=${PATH}:~/work/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin
    export CROSS_COMPILE=arm-linux-gnueabihf-
    ```
    입력한 내용 적용\
    `source ~/.bashrc`

3. cscope, ctags 설치 및 빌드

    ```
    sudo apt-get install ctags cscope
    cd ~/work/linux
    make bcm2709_defconfig
    make -j8 O=. SRCARCH=arm SUBARCH=bcm cscope tags
    ```
4. vim plugin 설정 (아래부터는 사용하시는 환경있다면, 패스하셔도 좋습니다.)
    ```
    sudo apt-get install vim
    mkdir -p ~/.vim/autoload ~/.vim/bundle
    curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
    ```
5. ~/.vimrc 파일을 설정

    `vi ~/.vimrc`

    아래 내용 입력
    ```
    execute pathogen#infect()
    syntax on
    filetype plugin indent on
    ```
6. cscope-maps 받기

    `git clone https://github.com/joe-skb7/cscope-maps.git ~/.vim/bundle/cscope-maps`

7. 기본적인 설정이 완료되었습니다. 잘 설치가 되었는지 확인하기 위해 소스코드를 확인해봅시다.
    ```
    cd ~/work/linux
    vi arch/arm/boot/compressed/head.S
    ```
    17번 라인의 AR_CLASS로 커서 이동, 해당 커서에서 "CTRL + ]" key를 동시에 누르면 4개정도의 AR_CLASS가 보이게 됩니다.\
    3을 입력하고 엔터를 누르면 해당 위치로 이동하게됩니다.


   
    





References
* https://www.raspberrypi.org/documentation/linux/kernel/building.md
* https://stackoverflow.com/questions/33676829/vim-configuration-for-linux-kernel-development
