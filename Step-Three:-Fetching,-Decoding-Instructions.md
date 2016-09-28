<h2>Step Three: Fetching, Decoding Instructions</h2>
<p>After designing the ALU, the rest of the processor design happens somewhat simultaneously; each part is tweaked and edited to interface with the others. When I was first designing the processor in Logisim, I found it easiest to start with a simple instruction decoder, and add features to it that I missed in the first iteration. However, once I finished the design in Logisim, the VHDL was very straightforward to write, and I did not have to switch between components very much.
</p>
<p>Fetching instructions is rather straightforward; the muCPU uses a shift register that is 16 bits wide (to accommodate the instruction word), and shifts 1 byte at a time. Because the shift register only shifts on the rising edge of the clock, multiple clock cycles are necessary to fetch an instruction.
</p>
<p>The total number of clocks ticks per instruction executed is always 4 clock ticks. The first two are for fetching the instruction (1 for the lower byte, 1 for the upper byte), and the next two are for execution of the instruction (1 for ALU and memory access, and 1 for writing back to the register file). The pipeline register is located in between the instruction fetch section and the execute section of the processor (which includes instruction decoding logic).
</p>
<p>The code for the instruction fetch portion of the chip:
</p>
<p><span></span>
</p>
<pre>library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;
entity instruction_fetch is
   generic (romstartaddr : natural := 128);
   port (clk : in std_logic;
         ringct0        : in std_logic;
         ringct1        : in std_logic;
         ringct2        : in std_logic;
         pc_in          : in std_logic_vector (15 downto 0);
         instr_byte_ser : in std_logic_vector (7 downto 0);
         instr_word_out    : out std_logic_vector (15 downto 0);
         pc_out         : out std_logic_vector (15 downto 0));
end instruction_fetch;
architecture structural of instruction_fetch is
   signal reg_we    : std_logic := '0';
   signal ishift_we : std_logic := '0';
   signal pcmux_out : std_logic_vector (15 downto 0) := (others =&gt; '0');
   signal pcinc_out : std_logic_vector (15 downto 0) := (others =&gt; '0');
   signal pcout_tmp : std_logic_vector (15 downto 0) := (others =&gt; '0');
   component instructionshifter is
      port (shift_in  : in  std_logic_vector (7 downto 0);
            clk       : in  std_logic;
            en        : in  std_logic;
            shift_out : out std_logic_vector (15 downto 0));
      end component;
      component adder is
         generic(dwidth : positive);
         port (a : in  std_logic_vector (dwidth-1 downto 0);
               b : in  std_logic_vector (dwidth-1 downto 0) := (dwidth-1 downto 1 =&gt; '0') &amp; '1';
               s : out std_logic_vector (dwidth-1 downto 0));
      end component;
      component reg is
         generic(dwidth : positive;
                 q_init : natural);
         port (D   : in  std_logic_vector (dwidth-1 downto 0);
               en  : in  std_logic;
               clk : in  std_logic;
               clr : in  std_logic := '0';
               Q   : out std_logic_vector (dwidth-1 downto 0));
      end component;
      component or_gate_2 is
         port (a : in  std_logic;
               b : in  std_logic;
               s : out std_logic);
      end component;
      component or_gate_3 is
         port (a : in  std_logic;
               b : in  std_logic;
               c : in  std_logic;
               s : out  std_logic);
      end component;
      component mux is
         generic (dwidth : positive);
            port (data_in_0 : in std_logic_vector(dwidth-1 downto 0);
                  data_in_1 : in std_logic_vector(dwidth-1 downto 0);
                  sel       : in std_logic;
                  data_out  : out std_logic_vector(dwidth-1 downto 0));
      end component;
begin
   --multiplexer for pc
   pcmux0 : mux generic map(dwidth    =&gt; 16)
                   port map(data_in_0 =&gt; pcinc_out,
                            data_in_1 =&gt; pc_in,
                            sel       =&gt; ringct2,
                            data_out  =&gt; pcmux_out);
    --adder; increments pc
   pcinc0 : adder generic map(dwidth =&gt; 16)
                     port map(a =&gt; pcout_tmp,
                              b =&gt; open,
                              s =&gt; pcinc_out);
   --register
   pcreg0 : reg generic map(dwidth =&gt; 16,
                            q_init =&gt; romstartaddr)
                   port map(D   =&gt; pcmux_out,
                            en  =&gt; reg_we,
                            clk =&gt; clk,
                            clr =&gt; open,
                            Q   =&gt; pcout_tmp);
   --specialized shift register
   ishift0 : instructionshifter port map(shift_in  =&gt; instr_byte_ser,
                                         clk       =&gt; clk,
                                         en        =&gt; ishift_we,
                                         shift_out =&gt; instr_word_out);
   --or gate to enable pc
   reg_we_or0 : or_gate_3 port map(a =&gt; ringct0,
                                   b =&gt; ringct1,
                                   c =&gt; ringct2,
                                   s =&gt; reg_we);
   --or gate to enable ishift instruction shifter
   ishift_we_or0 : or_gate_2 port map(a =&gt; ringct0,
                                      b =&gt; ringct1,
                                      s =&gt; ishift_we);
   --set pcout to value of temp signal
   pc_out &lt;= pcout_tmp;
end structural;<br>
</pre>
<p>The above code specifies how the aforementioned shift register should be connected to other components in the instruction fetcher. A RTL diagram of the components and their connections:
</p>
<p><img src="https://cdn.hackaday.io/images/2622151474212127323.PNG" width="484" height="437" style="width: 484px; height: 437px;">
</p>
<p>The code for the shift register is a lot simpler:
</p>
<pre>library ieee;
use ieee.std_logic_1164.all;
entity instructionshifter is
   port (shift_in  : in  std_logic_vector (7 downto 0);
         clk       : in  std_logic;
         en        : in  std_logic;
         shift_out : out  std_logic_vector (15 downto 0));
end instructionshifter;
architecture behavioral of instructionshifter is
   signal shift_tmp : std_logic_vector (15 downto 0) := (others =&gt; '0');
begin
   shift: process(shift_in, clk, en)
   begin
      if (rising_edge(clk)) then
         if (en = '1') then
            shift_tmp &lt;= shift_tmp (7 downto 0) &amp; shift_in;
         end if;
      end if;
   end process;
   shift_out &lt;= shift_tmp;
end behavioral;
</pre>
<p>The key to the operation of the shift register is in this line:
</p>
<pre>shift_tmp &lt;= shift_tmp (7 downto 0) &amp; shift_in;
</pre>
<p>This selects the lower byte of the signal stored in the shift register, concatenates it with the incoming byte, and stores it back in the shift register. This only occurs on the rising edge of the clock and when the "en" signal is equal to one. Now, on to decoding the instruction.
</p>
<p>The first few instructions for the ALU opcode are easy to decode; they share their value with the function bit in the instruction. For the next instructions, the branch instructions, the alu opcode is determined based on the instruction opcode and rt field. Since all of the branches are comparisons to zero, only one operand is supplied, allowing the rt field to be used as a function field.
</p>
<p><em>If this seems strange, this was taken right out of the MIPS Instruction Set; MIPS uses rt as a function register for compare to zero instructions to save opcodes for other instructions that may need more than one register.</em>
</p>
<p>In addition to branch instructions, there are load and store instructions that also will require the ALU to calculate the memory address (load immediate does not need addition, but I implemented it anyway for simplicity of designing the execution unit). If the instruction opcode supplied to the decoder is a load or store instruction (3 or 4), then the ALU opcode output should be 2 for addition. This explanation is a bit confusing, but should make more sense with a little bit of code.
</p>
<pre>alu_tmp &lt;=  "0010" when (is_mem = '1') else
            "1000" when (is_branch = '1' and rt_tmp = "000") else
            "1001" when (is_branch = '1' and rt_tmp = "001") else
            "1010" when (is_branch = '1' and rt_tmp = "010") else
            "1011" when (is_branch = '1' and rt_tmp = "011") else
            "1100" when (is_branch = '1' and rt_tmp = "100") else
            "1101" when (is_branch = '1' and rt_tmp = "101") else
            "0010" when (is_ldi = '1') else
            func (3 downto 0);
</pre>
<p>The signals is_branch, is_mem, and is_ldi are defined based on the opcode (and for is_ldi, the "rt" field as well).
</p>
<p>Now that the instruction decoder can determine the ALU opcode, the operands that the ALU will operate on must also be determined. For the r-type arithmetic instructions, rs and rt are the two registers that contain operands A and B (respectively). rd is the destination register and is not used by the ALU. For both the load and store instructions (and load immediate, again, only for simplicity), the ALU adds operand A with operand B; however, operand B is not from the register file, it is the 8-bit immediate specified by the instruction. This means that a mux must be used to determine whether operand B is an immediate or the contents of rt. The select signal for this mux is actually generated in the execute unit, but uses a 4-bit wide ctl signal generated by the instruction decoder.
</p>
<p>The signal for the multiplexer is an or of the following is_ldi, is_store, is_load. Ldi stands for load immediate, and store and load are store and load (duh). These three instructions are the only instructions that use an immediate operand in an arithmetic instruction (branches have a separate adder). The code that generates these three signals is as follows:
</p>
<pre>with opcode_tmp select
   is_load  &lt;= '1' when "10",
               '0' when others;
with opcode_tmp select
   is_store &lt;= '1' when "11",
               '0' when others;					 
   is_ldi &lt;= '1' when (opcode_tmp = "01" and rt_tmp = "110") else '0';
   is_branch &lt;= '1' when (opcode_tmp = "01" and (rt_tmp = "001" or rt_tmp = "010" or rt_tmp = "011" or rt_tmp = "100" or rt_tmp = "101")) else '0';
</pre>
<p>The final output of the instruction decoder are the register addresses of the operands. For r-type instructions both the address of rt and rs are needed, while for i-type instructions, only the address of rs is needed. The address of rs is always bits [13:11] of the instruction word, and rt is always bits [10:8]. The code for these outputs is as follows:</p>
<pre>rt_tmp <= instruction (10 downto 8);
...
rt <= rt_tmp;
</pre>
<p>Bits [10:8] are stored in the signal "rt_tmp" because some calculations depend on the value of rt to determine which instruction should be executed. The code for rs:</p>
<pre>rs  <= "000" when (is_ldi = '1') else instruction (13 downto 11);
</pre>
<p>The value of rs is set to zero when the instruction is a ldi (load immediate) because the ALU opcode for ldi is addition (to simplify design of the execution unit). If the value of rs was actually used for the addition, then the immediate that would be stored in rs would be the immediate + the address of rs.</p>
[Previous Step (Building an ALU)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Two:-Building-an-ALU) | [Next Step (Register File)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Four:-Register-File)