Welcome to the SilverPatcher wiki!
# RandomPLTGOTPolicy
通过修改SHT_DYNSYM节及call plt_stub指令，实现调整PLT/GOT位置。
PLT调整前：
```
Disassembly of section .plt:

00000000004004c0 <__stack_chk_fail@plt-0x10>:
  4004c0:	ff 35 42 0b 20 00    	pushq  0x200b42(%rip)        # 601008 <isxdigit@plt+0x200af8>
  4004c6:	ff 25 44 0b 20 00    	jmpq   *0x200b44(%rip)        # 601010 <isxdigit@plt+0x200b00>
  4004cc:	0f 1f 40 00          	nopl   0x0(%rax)

00000000004004d0 <__stack_chk_fail@plt>:
  4004d0:	ff 25 42 0b 20 00    	jmpq   *0x200b42(%rip)        # 601018 <isxdigit@plt+0x200b08>
  4004d6:	68 00 00 00 00       	pushq  $0x0
  4004db:	e9 e0 ff ff ff       	jmpq   4004c0 <__stack_chk_fail@plt-0x10>

00000000004004e0 <printf@plt>:
  4004e0:	ff 25 3a 0b 20 00    	jmpq   *0x200b3a(%rip)        # 601020 <isxdigit@plt+0x200b10>
  4004e6:	68 01 00 00 00       	pushq  $0x1
  4004eb:	e9 d0 ff ff ff       	jmpq   4004c0 <__stack_chk_fail@plt-0x10>

00000000004004f0 <strrchr@plt>:
  4004f0:	ff 25 32 0b 20 00    	jmpq   *0x200b32(%rip)        # 601028 <isxdigit@plt+0x200b18>
  4004f6:	68 02 00 00 00       	pushq  $0x2
  4004fb:	e9 c0 ff ff ff       	jmpq   4004c0 <__stack_chk_fail@plt-0x10>

0000000000400500 <__libc_start_main@plt>:
  400500:	ff 25 2a 0b 20 00    	jmpq   *0x200b2a(%rip)        # 601030 <isxdigit@plt+0x200b20>
  400506:	68 03 00 00 00       	pushq  $0x3
  40050b:	e9 b0 ff ff ff       	jmpq   4004c0 <__stack_chk_fail@plt-0x10>

0000000000400510 <isxdigit@plt>:
  400510:	ff 25 22 0b 20 00    	jmpq   *0x200b22(%rip)        # 601038 <isxdigit@plt+0x200b28>
  400516:	68 04 00 00 00       	pushq  $0x4
  40051b:	e9 a0 ff ff ff       	jmpq   4004c0 <__stack_chk_fail@plt-0x10>
```
PLT调整后：
```
Disassembly of section .plt:

00000000004004c0 <strrchr@plt-0x10>:
  4004c0:	ff 35 42 0b 20 00    	pushq  0x200b42(%rip)        # 601008 <__libc_start_main@plt+0x200af8>
  4004c6:	ff 25 44 0b 20 00    	jmpq   *0x200b44(%rip)        # 601010 <__libc_start_main@plt+0x200b00>
  4004cc:	0f 1f 40 00          	nopl   0x0(%rax)

00000000004004d0 <strrchr@plt>:
  4004d0:	ff 25 42 0b 20 00    	jmpq   *0x200b42(%rip)        # 601018 <__libc_start_main@plt+0x200b08>
  4004d6:	68 00 00 00 00       	pushq  $0x0
  4004db:	e9 e0 ff ff ff       	jmpq   4004c0 <strrchr@plt-0x10>

00000000004004e0 <isxdigit@plt>:
  4004e0:	ff 25 3a 0b 20 00    	jmpq   *0x200b3a(%rip)        # 601020 <__libc_start_main@plt+0x200b10>
  4004e6:	68 01 00 00 00       	pushq  $0x1
  4004eb:	e9 d0 ff ff ff       	jmpq   4004c0 <strrchr@plt-0x10>

00000000004004f0 <__stack_chk_fail@plt>:
  4004f0:	ff 25 32 0b 20 00    	jmpq   *0x200b32(%rip)        # 601028 <__libc_start_main@plt+0x200b18>
  4004f6:	68 02 00 00 00       	pushq  $0x2
  4004fb:	e9 c0 ff ff ff       	jmpq   4004c0 <strrchr@plt-0x10>

0000000000400500 <printf@plt>:
  400500:	ff 25 2a 0b 20 00    	jmpq   *0x200b2a(%rip)        # 601030 <__libc_start_main@plt+0x200b20>
  400506:	68 03 00 00 00       	pushq  $0x3
  40050b:	e9 b0 ff ff ff       	jmpq   4004c0 <strrchr@plt-0x10>

0000000000400510 <__libc_start_main@plt>:
  400510:	ff 25 22 0b 20 00    	jmpq   *0x200b22(%rip)        # 601038 <__libc_start_main@plt+0x200b28>
  400516:	68 04 00 00 00       	pushq  $0x4
  40051b:	e9 a0 ff ff ff       	jmpq   4004c0 <strrchr@plt-0x10>
```
GOT调整前：
```
DYNAMIC RELOCATION RECORDS
OFFSET           TYPE              VALUE 
0000000000600ff8 R_X86_64_GLOB_DAT  __gmon_start__
0000000000601018 R_X86_64_JUMP_SLOT  __stack_chk_fail@GLIBC_2.4
0000000000601020 R_X86_64_JUMP_SLOT  printf@GLIBC_2.2.5
0000000000601028 R_X86_64_JUMP_SLOT  strrchr@GLIBC_2.2.5
0000000000601030 R_X86_64_JUMP_SLOT  __libc_start_main@GLIBC_2.2.5
0000000000601038 R_X86_64_JUMP_SLOT  isxdigit@GLIBC_2.2.5
```
GOT调整后
```
DYNAMIC RELOCATION RECORDS
OFFSET           TYPE              VALUE 
0000000000600ff8 R_X86_64_GLOB_DAT  __gmon_start__
0000000000601018 R_X86_64_JUMP_SLOT  strrchr@GLIBC_2.2.5
0000000000601020 R_X86_64_JUMP_SLOT  isxdigit@GLIBC_2.2.5
0000000000601028 R_X86_64_JUMP_SLOT  __stack_chk_fail@GLIBC_2.4
0000000000601030 R_X86_64_JUMP_SLOT  printf@GLIBC_2.2.5
0000000000601038 R_X86_64_JUMP_SLOT  __libc_start_main@GLIBC_2.2.5
```
# 抓包的使用(Capture01CodeProvider)
当前为防止本地硬盘满，实现的是将流量转发出来。需配合分别编译Capture01Service/capserver.c和Capture01Service/capparser.c，前者作为接收服务，后者作为解析工具。
# bindshell(BindShellCodeProvider)
在某端口实现监听shell，连接之后输入的前8字节为密码，如果不正确连接就会关闭。
