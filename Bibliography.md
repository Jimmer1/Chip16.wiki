The wikipedia page on the Chip8 virtual machine can be useful background reading, it is the architecture that served as the basis for mine but there is little compatibility between the two:  
https://en.wikipedia.org/wiki/CHIP-8

The design of the SHR and SHL opcodes is heavily based on the SHR/SHL opcodes from the x86 instruction set. More information can be found here:  
https://c9x.me/x86/html/file_module_x86_id_285.html

The cycle counts for each instruction were derived with reference to [[Agner Fog's x86 Instruction Tables | https://www.agner.org/optimize/instruction_tables.pdf]]