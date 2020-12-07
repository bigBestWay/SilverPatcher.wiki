Welcome to the SilverPatcher wiki!
# RandomPLTGOTPolicy
通过修改SHT_DYNSYM节及call plt_stub指令，实现调整PLT/GOT位置。  
PLT调整前：
```
  40072f:	55                   	push   %rbp
  400730:	48 89 e5             	mov    %rsp,%rbp
  400733:	48 83 ec 40          	sub    $0x40,%rsp
  400737:	48 89 7d c8          	mov    %rdi,-0x38(%rbp)
  40073b:	48 8b 45 c8          	mov    -0x38(%rbp),%rax
  40073f:	48 89 45 f0          	mov    %rax,-0x10(%rbp)
  400743:	c7 45 dc 00 00 00 00 	movl   $0x0,-0x24(%rbp)
  40074a:	c7 45 e0 00 00 00 00 	movl   $0x0,-0x20(%rbp)
  400751:	c7 45 e4 00 00 00 00 	movl   $0x0,-0x1c(%rbp)
  400758:	c7 45 e8 00 00 00 00 	movl   $0x0,-0x18(%rbp)
  40075f:	eb 6b                	jmp    4007cc <isxdigit@plt+0x2bc>
  400761:	48 8b 45 f0          	mov    -0x10(%rbp),%rax
  400765:	0f b6 00             	movzbl (%rax),%eax
  400768:	0f be c0             	movsbl %al,%eax
  40076b:	89 c7                	mov    %eax,%edi
  40076d:	e8 9e fd ff ff       	callq  400510 <isxdigit@plt>
  400772:	85 c0                	test   %eax,%eax
  400774:	74 0d                	je     400783 <isxdigit@plt+0x273>
  400776:	83 45 dc 01          	addl   $0x1,-0x24(%rbp)
  40077a:	c7 45 e0 01 00 00 00 	movl   $0x1,-0x20(%rbp)
  400781:	eb 44                	jmp    4007c7 <isxdigit@plt+0x2b7>
  400783:	48 8b 45 f0          	mov    -0x10(%rbp),%rax
  400787:	0f b6 00             	movzbl (%rax),%eax
  40078a:	3c 3a                	cmp    $0x3a,%al
  40078c:	75 30                	jne    4007be <isxdigit@plt+0x2ae>
  40078e:	83 7d dc 00          	cmpl   $0x0,-0x24(%rbp)
  400792:	75 11                	jne    4007a5 <isxdigit@plt+0x295>
  400794:	83 7d e4 00          	cmpl   $0x0,-0x1c(%rbp)
  400798:	7e 0b                	jle    4007a5 <isxdigit@plt+0x295>
  40079a:	c7 45 e0 01 00 00 00 	movl   $0x1,-0x20(%rbp)
  4007a1:	83 45 e8 01          	addl   $0x1,-0x18(%rbp)
  4007a5:	83 7d dc 04          	cmpl   $0x4,-0x24(%rbp)
  4007a9:	7f 2c                	jg     4007d7 <isxdigit@plt+0x2c7>
  4007ab:	83 7d e8 01          	cmpl   $0x1,-0x18(%rbp)
  4007af:	7f 26                	jg     4007d7 <isxdigit@plt+0x2c7>
  4007b1:	c7 45 dc 00 00 00 00 	movl   $0x0,-0x24(%rbp)
  4007b8:	83 45 e4 01          	addl   $0x1,-0x1c(%rbp)
  4007bc:	eb 09                	jmp    4007c7 <isxdigit@plt+0x2b7>
  4007be:	c7 45 e0 00 00 00 00 	movl   $0x0,-0x20(%rbp)
  4007c5:	eb 10                	jmp    4007d7 <isxdigit@plt+0x2c7>
  4007c7:	48 83 45 f0 01       	addq   $0x1,-0x10(%rbp)
  4007cc:	48 8b 45 f0          	mov    -0x10(%rbp),%rax
  4007d0:	0f b6 00             	movzbl (%rax),%eax
  4007d3:	84 c0                	test   %al,%al
  4007d5:	75 8a                	jne    400761 <isxdigit@plt+0x251>
  4007d7:	83 7d e4 01          	cmpl   $0x1,-0x1c(%rbp)
  4007db:	7e 12                	jle    4007ef <isxdigit@plt+0x2df>
  4007dd:	83 7d e4 07          	cmpl   $0x7,-0x1c(%rbp)
  4007e1:	7f 0c                	jg     4007ef <isxdigit@plt+0x2df>
  4007e3:	83 7d e8 01          	cmpl   $0x1,-0x18(%rbp)
  4007e7:	7f 06                	jg     4007ef <isxdigit@plt+0x2df>
  4007e9:	83 7d dc 04          	cmpl   $0x4,-0x24(%rbp)
  4007ed:	7e 09                	jle    4007f8 <isxdigit@plt+0x2e8>
  4007ef:	c7 45 ec 00 00 00 00 	movl   $0x0,-0x14(%rbp)
  4007f6:	eb 50                	jmp    400848 <isxdigit@plt+0x338>
  4007f8:	83 7d e0 01          	cmpl   $0x1,-0x20(%rbp)
  4007fc:	75 09                	jne    400807 <isxdigit@plt+0x2f7>
  4007fe:	c7 45 ec 01 00 00 00 	movl   $0x1,-0x14(%rbp)
  400805:	eb 41                	jmp    400848 <isxdigit@plt+0x338>
  400807:	83 7d e4 06          	cmpl   $0x6,-0x1c(%rbp)
  40080b:	7f 34                	jg     400841 <isxdigit@plt+0x331>
  40080d:	48 8b 45 c8          	mov    -0x38(%rbp),%rax
  400811:	be 3a 00 00 00       	mov    $0x3a,%esi
  400816:	48 89 c7             	mov    %rax,%rdi
  400819:	e8 d2 fc ff ff       	callq  4004f0 <strrchr@plt>
```
PLT调整后：
```
  40072f:	55                   	push   %rbp
  400730:	48 89 e5             	mov    %rsp,%rbp
  400733:	48 83 ec 40          	sub    $0x40,%rsp
  400737:	48 89 7d c8          	mov    %rdi,-0x38(%rbp)
  40073b:	48 8b 45 c8          	mov    -0x38(%rbp),%rax
  40073f:	48 89 45 f0          	mov    %rax,-0x10(%rbp)
  400743:	c7 45 dc 00 00 00 00 	movl   $0x0,-0x24(%rbp)
  40074a:	c7 45 e0 00 00 00 00 	movl   $0x0,-0x20(%rbp)
  400751:	c7 45 e4 00 00 00 00 	movl   $0x0,-0x1c(%rbp)
  400758:	c7 45 e8 00 00 00 00 	movl   $0x0,-0x18(%rbp)
  40075f:	eb 6b                	jmp    4007cc <__libc_start_main@plt+0x2bc>
  400761:	48 8b 45 f0          	mov    -0x10(%rbp),%rax
  400765:	0f b6 00             	movzbl (%rax),%eax
  400768:	0f be c0             	movsbl %al,%eax
  40076b:	89 c7                	mov    %eax,%edi
  40076d:	e8 6e fd ff ff       	callq  4004e0 <isxdigit@plt>
  400772:	85 c0                	test   %eax,%eax
  400774:	74 0d                	je     400783 <__libc_start_main@plt+0x273>
  400776:	83 45 dc 01          	addl   $0x1,-0x24(%rbp)
  40077a:	c7 45 e0 01 00 00 00 	movl   $0x1,-0x20(%rbp)
  400781:	eb 44                	jmp    4007c7 <__libc_start_main@plt+0x2b7>
  400783:	48 8b 45 f0          	mov    -0x10(%rbp),%rax
  400787:	0f b6 00             	movzbl (%rax),%eax
  40078a:	3c 3a                	cmp    $0x3a,%al
  40078c:	75 30                	jne    4007be <__libc_start_main@plt+0x2ae>
  40078e:	83 7d dc 00          	cmpl   $0x0,-0x24(%rbp)
  400792:	75 11                	jne    4007a5 <__libc_start_main@plt+0x295>
  400794:	83 7d e4 00          	cmpl   $0x0,-0x1c(%rbp)
  400798:	7e 0b                	jle    4007a5 <__libc_start_main@plt+0x295>
  40079a:	c7 45 e0 01 00 00 00 	movl   $0x1,-0x20(%rbp)
  4007a1:	83 45 e8 01          	addl   $0x1,-0x18(%rbp)
  4007a5:	83 7d dc 04          	cmpl   $0x4,-0x24(%rbp)
  4007a9:	7f 2c                	jg     4007d7 <__libc_start_main@plt+0x2c7>
  4007ab:	83 7d e8 01          	cmpl   $0x1,-0x18(%rbp)
  4007af:	7f 26                	jg     4007d7 <__libc_start_main@plt+0x2c7>
  4007b1:	c7 45 dc 00 00 00 00 	movl   $0x0,-0x24(%rbp)
  4007b8:	83 45 e4 01          	addl   $0x1,-0x1c(%rbp)
  4007bc:	eb 09                	jmp    4007c7 <__libc_start_main@plt+0x2b7>
  4007be:	c7 45 e0 00 00 00 00 	movl   $0x0,-0x20(%rbp)
  4007c5:	eb 10                	jmp    4007d7 <__libc_start_main@plt+0x2c7>
  4007c7:	48 83 45 f0 01       	addq   $0x1,-0x10(%rbp)
  4007cc:	48 8b 45 f0          	mov    -0x10(%rbp),%rax
  4007d0:	0f b6 00             	movzbl (%rax),%eax
  4007d3:	84 c0                	test   %al,%al
  4007d5:	75 8a                	jne    400761 <__libc_start_main@plt+0x251>
  4007d7:	83 7d e4 01          	cmpl   $0x1,-0x1c(%rbp)
  4007db:	7e 12                	jle    4007ef <__libc_start_main@plt+0x2df>
  4007dd:	83 7d e4 07          	cmpl   $0x7,-0x1c(%rbp)
  4007e1:	7f 0c                	jg     4007ef <__libc_start_main@plt+0x2df>
  4007e3:	83 7d e8 01          	cmpl   $0x1,-0x18(%rbp)
  4007e7:	7f 06                	jg     4007ef <__libc_start_main@plt+0x2df>
  4007e9:	83 7d dc 04          	cmpl   $0x4,-0x24(%rbp)
  4007ed:	7e 09                	jle    4007f8 <__libc_start_main@plt+0x2e8>
  4007ef:	c7 45 ec 00 00 00 00 	movl   $0x0,-0x14(%rbp)
  4007f6:	eb 50                	jmp    400848 <__libc_start_main@plt+0x338>
  4007f8:	83 7d e0 01          	cmpl   $0x1,-0x20(%rbp)
  4007fc:	75 09                	jne    400807 <__libc_start_main@plt+0x2f7>
  4007fe:	c7 45 ec 01 00 00 00 	movl   $0x1,-0x14(%rbp)
  400805:	eb 41                	jmp    400848 <__libc_start_main@plt+0x338>
  400807:	83 7d e4 06          	cmpl   $0x6,-0x1c(%rbp)
  40080b:	7f 34                	jg     400841 <__libc_start_main@plt+0x331>
  40080d:	48 8b 45 c8          	mov    -0x38(%rbp),%rax
  400811:	be 3a 00 00 00       	mov    $0x3a,%esi
  400816:	48 89 c7             	mov    %rax,%rdi
  400819:	e8 b2 fc ff ff       	callq  4004d0 <strrchr@plt>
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
