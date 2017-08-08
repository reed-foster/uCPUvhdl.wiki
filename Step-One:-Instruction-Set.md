# Instruction Set Design

When designing a CPU, the first thing to consider is what features/capabilities you want it to support. There are two main design philosophies when it comes to designing instructions for an architecture. Originally, when computers first emerged, memory was very expensive, so data and instruction widths were kept to a minimum in order to reduce cost. In addition, processors supported a wide variety of simple to complex instructions; they supported memory addressing for arithmetic operations, and some instructions executed multiple steps. Programmers used a small amount of complex instructions to minimize memory usage. However, with technological advancements and shrinking transistor sizes, manufacturers could fit more and more transistors onto integrated circuits, improving the storage capacity and processing power of computers. With an increase in storage capacity, programmers didn't have to worry as much about how many bytes their code took up; instead, they could focus on the speed of their code. With this increase of memory came the second design philosophy known as RISC, for Reduced Instruction Set Computing (while the previously mentioned design philosophy came to be known as CISC, or Complex Instruction Set Computing) . RISC processors are designed based on the idea of executing many very simple instructions very quickly, rather than a few complex instructions that each take a while to execute. Since CISC style processors are inherently more complicated to design, often times with multiple instruction bit widths and very complicated decoding circuitry, I decided to base the muCPU design off of a very simple (in some aspects) RISC style instruction set: MIPS. The MIPS Instruction Set consists of three types of operations: r-type, i-type, and j-type. As one might suspect, the "r" in r-type is for register, while the "i" and "j" in i-type and j-type are for immediate and jump.

MIPS is a load-store architecture (meaning that memory is only accessed through load and store operations; arithmetic is done with a register file, a small bank of very fast memory) implemented with a pipeline, in fact, its name used to stand for Microprocessor without Interlocked Pipeline Stages. This basically means that each section of the pipeline takes one clock cycle to execute. MIPS uses a classic five-stage RISC pipeline consisting of the following stages: Instruction Fetch, Instruction Decode (and usually operand fetch), Execute, Memory Access, and Write Back. One of the problems with pipelining is that it introduces situations known as hazards. Hazards include structural, data, and branch hazards. Structural hazards are usually eliminated fairly easily; insert another adder here or there and usually all structural hazards are eliminated. Sometimes more complicated methods (such as register renaming) are required. Data hazards can occur when an instruction operates on data that has not yet been written back to the register file. Here's an example:

```
lb r2, 126(r5) ;load byte located in memory location (126 + contents of r5) into r2
add r2, r3, r4 ;add r3 and r4, storing the result in r2
```

The first instruction loads a byte from memory into `r2`, however, it takes 5 clock cycles for the instruction to be completed, so the second instruction will use an old value in `r2`, which is not what the programmer expects. One of the methods to negate this hazard is forwarding, a strategy that I used in my 32 bit MIPS CPU. In my implementation for that project, I save a small list of values and their corresponding register addresses that they are intended for. This list is located in the execution stage of the pipeline, and when operands arrive from the decode stage, they are compared with the list and replaced with an updated value if necessary.

Finally, there are branch hazards. Branch hazards occur any time that a conditional branch instruction is fetched. When the next instruction is fetched, should it be from the address if the branch is taken, or from the next incremental address. To give the processor a little bit of time to make this decision, the MIPS architecture executes every instruction in the slot after the branch instruction, the branch-delay slot. Next, the outcome of the branch is predicted, and the branch instruction is speculatively executed, meaning that the next instruction that is fetched could be wrong. By the time the original branch instruction is actually executed, only one potentially incorrect instruction has been fetched, so the performance hit is minimal if an incorrect prediction is made; about the same as if the pipeline were stalled until the outcome of the branch instruction was determined. If the branch is predicted correctly, then hey, that's great.

All right, back to the project. Since this my first CPU design on an FPGA, I wanted to keep it simple. Instead of a 5-stage pipeline, the muCPU has 2-stages, which also conveniently eliminates both data and branch hazards (because of branch delay slot execution, it still executes the instruction after the branch). This is not the only change to the MIPS design that I made. Instead of 32 bits for an instruction, the muCPU uses 16. In addition, each pipeline stage takes four clock cycles to execute, and the first stage idles for most of the third and all of the fourth clock cycle (shame on me for bad pipelining). Finally, since the muCPU instruction width is half the length of that of MIPS, the muCPU register file is much smaller, and the instructions are not binary compatible (duh). I guess with all of these changes, the final design that I have produced is a far cry from MIPS, but the original intent was to produce something fairly similar.

Originally, I chose to only implement the first two instruction types (r- and i-type) because with an 8 bit processor, the additional immediate bits that the j-type instruction provides are useless; I only need an 8-bit immediate, not 26 (the jmp address bit width). Eventually, I extended the program counter width to 16-bits to increase program size. However, I did not decide to add a new jump instruction, as I had already used up all 4 opcodes, and thus would have had to change my instruction set format. In order to jump, I use the bez with the operand r0 (register0 is hardwired to 0) as an unconditional branch. Unfortunately, it is not exactly the same as the jmp instruction; instead of setting the program counter to the specified jump address, a bez r0 increments (or decrements) the program counter by the specified address.

Below I have included a table of the bit pattern for each two-byte (16-bit) instruction that the muCPU processor supports. The bottom row of the table shows the bit ranges for each component of the instruction (for example, the first field (the opcode) is two bits; bits 15 and 14).

<table>
<tbody>
<tr>
	<th colspan="5">Instruction
	</th>
	<th>Semantics
	</th>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>0
	</td>
	<td>sll; rd = rs &lt;&lt; rt
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>1
	</td>
	<td>srl; rd = rs &gt;&gt; rt
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>2
	</td>
	<td>add; rd = rs + rt
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>3
	</td>
	<td>sub; rd = rs - rt
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>4
	</td>
	<td>nand; rd = ~(rs &amp; rt)
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>5
	</td>
	<td>nor; rd = ~(rs | rt)
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>6
	</td>
	<td>and; rd = rs &amp; rt
	</td>
</tr>
<tr>
	<td>0
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td>rd
	</td>
	<td>7
	</td>
	<td>or; rd = rs | rt
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>0
	</td>
	<td colspan="2">imm
	</td>
	<td>bez; rs==0 ? pc += imm: pc += 2
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>1
	</td>
	<td colspan="2">imm
	</td>
	<td>bnez; rs!=0 ? pc += imm: pc += 2
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>2
	</td>
	<td colspan="2">imm
	</td>
	<td>bgez; rs&gt;=0 ? pc += imm: pc += 2
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>3
	</td>
	<td colspan="2">imm
	</td>
	<td>blez; rs&lt;=0 ? pc += imm: pc += 2
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>4
	</td>
	<td colspan="2">imm
	</td>
	<td>bgz; rs&gt;0 ? pc += imm: pc += 2
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>5
	</td>
	<td colspan="2">imm
	</td>
	<td>blz; rs&lt;0 ? pc += imm: pc += 2
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>rs
	</td>
	<td>6
	</td>
	<td colspan="2">imm
	</td>
	<td>ldi; rs &lt;= imm
	</td>
</tr>
<tr>
	<td>2
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td colspan="2">imm
	</td>
	<td>lb; rt &lt;= RAM[rs + imm]
	</td>
</tr>
<tr>
	<td>3
	</td>
	<td>rs
	</td>
	<td>rt
	</td>
	<td colspan="2">imm
	</td>
	<td>sb; rt =&gt; RAM[rs + imm]
	</td>
</tr>
<tr>
	<td>[15:14]
	</td>
	<td>[13:11]
	</td>
	<td>[10:8]
	</td>
	<td>[7:5]
	</td>
	<td>[4:0]
	</td>
	<td><br>
	</td>
</tr>
</tbody>
</table>

[Next Step (Building an ALU)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Two:-Building-an-ALU)