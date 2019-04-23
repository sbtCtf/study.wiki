# 初級
[The purpose of this paper is to learn the basics of 64 bits buffer overflow.](https://dl.packetstormsecurity.net/papers/attack/64bit-overflow.pdf)


<details><summary>【準備】 GDB初期設定ファイル作成</summary><div>

```Shell
tee ~/.gdbinit <<EOF >/dev/null
file ./bof
set disassembly-flavor intel
layout asm
layout regs
break *main+109
disassemble main
define aaa
run AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
end
EOF

```
</div></details>

<details><summary>【準備】 ｃソースファイル作成</summary><div>

```C
tee ~/bof.c <<EOF >/dev/null
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int main(int argc, char **argv) {
    char buffer[256];
    if(argc != 2) {
        exit(0);
    }
    printf("%p\n", buffer);
    strcpy(buffer, argv[1]);
    printf("%s\n", buffer);
    return 0;
}
EOF

```
</div></details>

<details><summary>【手順】 コピペ用</summary><div>

```
gcc -m64 bof.c -o bof -z execstack -fno-stack-protector

run $(python -c 'print("A" * 300)')
run $(python -c 'print("A" * 264 + "\x7f\xff\xff\xff\xdc\x90"[::-1])')
run $(python -c 'print("A" * 264)')
x/20xg $rsp
0x7fffffffe190: 0x00007fffffffe388      0x00000002ffffe2e0

7f ff ff ff e3 88
```
</div></details>


[ももいろテクノロジー x64でスタックバッファオーバーフローをやってみる](http://inaz2.hatenablog.com/entry/2014/07/04/001851)

[Linux Interactive Exploit Development
with GDB and PEDA](http://ropshell.com/peda/Linux_Interactive_Exploit_Development_with_GDB_and_PEDA_Slides.pdf)


# 中級
[namdicul's blog 2018 SECCON CTFで出題された「classic pwn」のwriteup](http://tomonori4565.hatenablog.com/entry/2018/11/12/152738)

# 64bit環境で32bitアプリのテスト
[Ubuntu 14.04 64bit で 32bit アプリを動作させる方法](http://agekuno.hatenablog.com/entry/2014/10/22/190712)

<details><summary>【準備】 実行環境とコンパイル環境</summary><div>

```Shell
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386
sudo apt-get install gcc-multilib g++-multilib
```
</div></details>

[最強の dotfiles 駆動開発と GitHub で管理する運用方法](https://qiita.com/b4b4r07/items/b70178e021bef12cd4a2)

[x86/x86-64/ARM/AArch64/PowerPC/PowerPC64のアセンブリコードを読んでみる - ももいろテクノロジー](http://inaz2.hatenablog.com/entry/2015/11/21/182410)

<details><summary>【準備】 各アーキテクチャ用のgccとobjdumpをインストール</summary><div>

```Shell
sudo apt-get update
sudo apt-get -y install gcc libc6-dev-i386 gcc-arm-linux-gnueabi gcc-aarch64-linux-gnu gcc-powerpc-linux-gnu gcc-powerpc64le-linux-gnu binutils-multiarch
```
</div></details>

# GDB使い方
[GDB マニュアル](http://www.asahi-net.or.jp/~wg5k-ickw/html/online/gdb-4.18/gdb_toc.html)

[gdbの使い方のメモ - ももいろテクノロジー](http://inaz2.hatenablog.com/entry/2014/05/03/044943)
