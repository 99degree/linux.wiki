	=> meminfo
	DRAM:  6 GiB
	Walking pagetable at 00000001fff00000, va_bits: 36. Using 3 levels
	[0x000001fff01000]                        |  Table |            |               |
	  [0x000001fff02000]                      |  Table |            |               |
		[0x00000000001000 - 0x00000000200000] |  Pages | PXN UXN    | Device-nGnRnE | Non-shareable
	  [0x00000000200000 - 0x00000040000000]   |  Block | PXN UXN    | Device-nGnRnE | Non-shareable
	[0x00000040000000 - 0x00000080000000]     |  Block | PXN UXN    | Device-nGnRnE | Non-shareable
	[0x000001fff03000]                        |  Table |            |               |
	  [0x00000080000000 - 0x00000080800000]   |  Block | RWX        | Normal        | Inner-shareable
	  [0x000001fff08000]                      |  Table |            |               |
		[0x00000080800000 - 0x00000080820000] |  Pages | RWX        | Normal        | Inner-shareable
		[0x00000080820000 - 0x00000080840000] |  Pages | RWX        | Normal-NC     | Inner-shareable
		[0x00000080840000 - 0x00000080900000] |  Pages | RWX        | Normal        | Inner-shareable
		[0x00000080900000 - 0x00000080a00000] |  Pages | RWX        | Normal-NC     | Inner-shareable
	  [0x000001fff09000]                      |  Table |            |               |
		[0x00000080a00000 - 0x00000080b00000] |  Pages | RWX        | Normal-NC     | Inner-shareable
		[0x00000080b00000 - 0x00000080c00000] |  Pages | RWX        | Normal        | Inner-shareable
	  [0x00000080c00000 - 0x0000009c000000]   |  Block | RWX        | Normal        | Inner-shareable
	  [0x0000009c000000 - 0x0000009ca00000]   |  Block | RWX        | Normal-NC     | Inner-shareable
	  [0x0000009ca00000 - 0x000000bcc00000]   |  Block | RWX        | Normal        | Inner-shareable
	[0x000000c0000000 - 0x00000200000000]     |  Block | RWX        | Normal        | Inner-shareable

	Region           Base     Size      End      Gap
	------------------------------------------------
	video        1fff00000        0 1fff00000
	code         1ffdc0000   13f480 1ffeff480      b80
	malloc       1efda1000 1001f000 1ffdc0000        0
	board_info   1efda0e10      1e8 1efda0ff8        8
	global_data  1efda0c60      1a8 1efda0e08        8
	devicetree   1efd8c220    14a28 1efda0c48       18
	stack        1eed8c210  1000000 1efd8c210       10
	lmb          1eed8c210        0 1eed8c210        0
	lmb          1eecc1000    cb210 1eed8c210        0
	lmb          1ca200000 24ac1000 1eecc1000        0
	lmb          fa601000 cfbff000 1ca200000        0
	lmb          9d800000 5ce01000 fa601000        0
	lmb          9c000000  1800000 9d800000        0
	lmb          93b15000  84eb000 9c000000        0
	lmb          8ee00000  4d15000 93b15000        0
	lmb          86000000  8e00000 8ee00000        0
	lmb          808ff000  5701000 86000000        0
	lmb          80000000   8ff000 808ff000        0
	free         80000000 80000000 100000000 ffffffff80000000
