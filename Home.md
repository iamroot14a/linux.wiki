Welcome to the Iammroot 14 Team wiki!

* [Iamroot Study Log](#iamroot-study-log)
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

*참조
https://www.raspberrypi.org/documentation/linux/kernel/building.md

3. cscope, ctags 설치

    `sudo apt-get install ctags cscope`
    ```
    cd ~/work/linu치x
    make bcm2709_defconfig
    make -j8 O=. SRCARCH=arm SUBARCH=bcm cscope tags
    ```


아래 사이트를 보고 cscope 및 tags설정을 했습니다
https://stackoverflow.com/questions/33676829/vim-configuration-for-linux-kernel-development


# 5. vim plugin(선택사항) 
```
mkdir -p ~/.vim/autoload ~/.vim/bundle && \
curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```

위 커맨드 입력후 ~/.vimrc 파일에 아래 내용 입력하시면 됩니다.

```
execute pathogen#infect()
syntax on
filetype plugin indent on
```

위 설정이 완료되었으면 최종적으로 아래 커맨드 입력하면 cscope 사용가능합니다


git clone https://github.com/joe-skb7/cscope-maps.git ~/.vim/bundle/cscope-maps
