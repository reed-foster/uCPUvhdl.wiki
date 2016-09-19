<h2>Step Two: Building an ALU</h2>
<p>Now that the instruction set is defined, the next logical step is to build an ALU to execute these instructions. The first eight instructions are arithmetic instructions that need to be implemented, so the ALU must support left shifts, right shifts, addition, subtraction, bitwise nand, bitwise nor, bitwise and, and bitwise or. In addition, there are 6 instructions  to compare a number with zero, so the ALU must have a comparator. Finally, for memory instructions load byte (lb) and store byte (sb), a calculation must be made to determine the memory address. Since it is a simple add instruction, no further instructions must be implemented. Here's a list of the instructions that the ALU executes, along with the corresponding "alu_opcode":
</p>
<table>
<tbody>
<tr>
	<th>alu_opcode
	</th>
	<th>Associated Instruction
	</th>
</tr>
<tr>
	<td>0
	</td>
	<td>sll
	</td>
</tr>
<tr>
	<td>1
	</td>
	<td>srl
	</td>
</tr>
<tr>
	<td>2
	</td>
	<td>add
	</td>
</tr>
<tr>
	<td>3
	</td>
	<td>sub
	</td>
</tr>
<tr>
	<td>4
	</td>
	<td>nand
	</td>
</tr>
<tr>
	<td>5
	</td>
	<td>nor
	</td>
</tr>
<tr>
	<td>6
	</td>
	<td>and
	</td>
</tr>
<tr>
	<td>7
	</td>
	<td>or
	</td>
</tr>
<tr>
	<td>8
	</td>
	<td>sez (set if equal to zero)
	</td>
</tr>
<tr>
	<td>9
	</td>
	<td>snez (set if not equal to zero)
	</td>
</tr>
<tr>
	<td>a
	</td>
	<td>sgez
	</td>
</tr>
<tr>
	<td>b
	</td>
	<td>slez
	</td>
</tr>
<tr>
	<td>c
	</td>
	<td>sgz
	</td>
</tr>
<tr>
	<td>d
	</td>
	<td>slz
	</td>
</tr>
</tbody>
</table>
<p>In addition to defining how the ALU should operate on the provided operands, the interface to the component must also be defined.
</p>
<pre>entity alu is
   port (A  : in std_logic_vector (7 downto 0);
         B  : in std_logic_vector (7 downto 0);
         op : in std_logic_vector (5 downto 0);
         R  : out std_logic_vector(7 downto 0));
end alu;
</pre>
<p>As you can see, the muCPU ALU takes two bytes and operates on them based upon a 5 bit opcode (5 is used to allow for additional operations for future revisions), and outputs a one byte result R.
</p>
<p>Next, the "guts" of the component, the architecture, must be defined. The add, subtract, bitwise operations, and comparison operations are trivial to implement in VHDL. The ieee.numeric_std library allows for many arithmetic operations, and the ieee.std_logic_1164 library provides support for bitwise and comparison operations (since we're comparing to zero). The shift operations are slightly more complex because they perform a shift based upon an arbitrary amount in less than one clock cycle. Shifters that can shift like this are called barrel shifters and are much more expensive than a shift register; an 8 bit barrel shifter requires 24 multiplexers (each with ~14 transistors using CMOS), whereas its shift register counterpart uses 8 registers (each with ~12 transistors using CMOS). Furthermore, as the number of bits being shifted increases, signal propagation becomes a concern for high speed circuits such as a CPU. Fortunately, with an 8 bit system on a powerful FPGA, these are not problems. Here's a logic diagram of a right shifter:
</p>
<p><img src="https://cdn.hackaday.io/images/3654131465363044246.png" width="319" height="337" style="width: 319px; height: 337px;">
</p>
<p>And VHDL code:
</p>
<pre>--srl function
with bshort select
   shift_rt &lt;= "0" &amp; A (7 downto 1) when      "001",
               "00" &amp; A (7 downto 2) when     "010",
               "000" &amp; A (7 downto 3) when    "011",
               "0000" &amp; A (7 downto 4) when   "100",
               "00000" &amp; A (7 downto 5) when  "101",
               "000000" &amp; A (7 downto 6) when "110",
               "0000000" &amp; A (7) when         "111",
               A when                         others;
</pre>In this VHDL, bshort is the lower 3 bits of operand B, and shift_rt is the signal that is muxed with all of the other signals from arithmetic operations. Depending on the value of bshort, an increasing amount of zeros is concatenated with decreasing amounts of bits from A. A similar block of code is used for the left shift operation. I've included the VHDL for the ALU below:
<pre>library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;
entity alu is
   port (A  : in std_logic_vector (7 downto 0);
         B  : in std_logic_vector (7 downto 0);
         op : in std_logic_vector (5 downto 0);
         R  : out std_logic_vector(7 downto 0));
end alu;
architecture dataflow of alu is
   signal bshort : std_logic_vector(2 downto 0) := "000";
   signal shift_rt, shift_lf, addval, subval, bez_res, bnez_res, bgez_res, blez_res, bgz_res, blz_res : std_logic_vector(7 downto 0);
begin
   bshort &lt;= B(2 downto 0);
   --sll function
   with bshort select
      shift_lf &lt;= A (6 downto 0) &amp; "0" when      "001",
                  A (5 downto 0) &amp; "00" when     "010",
                  A (4 downto 0) &amp; "000" when    "011",
                  A (3 downto 0) &amp; "0000" when   "100",
                  A (2 downto 0) &amp; "00000" when  "101",
                  A (1 downto 0) &amp; "000000" when "110",
                  A (0) &amp; "0000000" when         "111",
                  A when                         others;
   --srl function
   with bshort select
      shift_rt &lt;= "0" &amp; A (7 downto 1) when      "001",
                  "00" &amp; A (7 downto 2) when     "010",
                  "000" &amp; A (7 downto 3) when    "011",
                  "0000" &amp; A (7 downto 4) when   "100",
                  "00000" &amp; A (7 downto 5) when  "101",
                  "000000" &amp; A (7 downto 6) when "110",
                  "0000000" &amp; A (7) when         "111",
                  A when                         others;
   --Arithmetic
   addval &lt;= std_logic_vector(signed(A) + signed(B));
   subval &lt;= std_logic_vector(signed(A) - signed(B));
   --Testing function
   bez_res  &lt;=   "11111111" when (A = "00000000") else "00000000";                     --if A == 0 then branch
   bnez_res &lt;=   "00000000" when (A = "00000000") else "11111111";                     --if A != 0 then branch
   bgez_res &lt;=   "11111111" when (A(7) /= '1') else "00000000";                        --if A is not negative (A &gt;= 0) then branch
   blez_res &lt;=   "11111111" when (A = "00000000" or A(7) = '1') else "00000000";       --if A is zero or negative (A &lt;= 0) then branch
   bgz_res  &lt;=   "11111111" when (A /= "00000000" and A(7) /= '1') else "00000000";    --if A is not zero and not negative (A &gt; 0) then branch
   blz_res  &lt;=   "11111111" when (A(7) = '1') else "00000000";                         --if A is negative (A &lt; 0) then branch
   --Output generation
   with op select
      R &lt;= shift_lf when      "000000",
           shift_rt when      "000001",
           addval when        "000010",
           subval when        "000011",
           not (A and B) when "000100",
           not (A or B) when  "000101",
           A and B when       "000110",
           A or B when        "000111",
           bez_res when       "100000",
           bnez_res when      "100001",
           bgez_res when      "100010",
           blez_res when      "100011",
           bgz_res when       "100100",
           blz_res when       "100101",
           "00000000" when    others; --also useful for debugging whether the correct opcode is being generated by instruction decoder
end dataflow;
</pre>
<p>In the testing portion of the code, I compare the operand A to zero. Equal to zero and not equal to zero comparisons are easy; the ieee.std_logic_1164 provides equal to comparisons for A and a string literal. However, since the synthesizer doesn't know whether A is signed or unsigned, it is impossible for it to do less than or greater than comparisons. <em>Note, at the time I designed this section of code, I did not have a great understanding of the ieee.numeric_std library, so I used my own logic instead.</em> If A is greater than or equal to zero (A&gt;=0), that means that A is not negative, and with two's complement representation of A, that means that the msb (most significant bit) of A must be 0 (or not 1). Similarly, for a less than zero comparison (A&lt;0), the msb of A <strong>must</strong> be equal to 1 because A must be negative. This produces the code:
</p>
<pre>bgez_res  &lt;=   "11111111" when (A(7) /= '1') else "00000000";
blz_res  &lt;=   "11111111" when (A(7) = '1') else "00000000";
</pre>For the other two comparison functions (greater than 0 and less than or equal to zero), an additional statement is required to ensure that A is not equal to zero (for A&gt;0) or that A is equal to zero (for Alt&amp;;=0).
<pre>bgz_res  &lt;=   "11111111" when (A /= "00000000" and A(7) /= '1') else "00000000";
blez_res  &lt;=   "11111111" when (A = "00000000" or A(7) = '1') else "00000000";
</pre>Note that for the bgz function, A must not equal zero <strong>and</strong> A must be positive, while for the blez function, A must equal zero <strong>or</strong> A must be negative.
<p>The rest of the code for the ALU component is not very exciting, just signal declaration and a mux of the outputs depending on the opcode.
</p>
[Previous Step (Instruction Set)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-One:-Instruction-Set) | [Next Step (Fetching, Decoding Instructions)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Three:-Fetching,-Decoding-Instructions) 