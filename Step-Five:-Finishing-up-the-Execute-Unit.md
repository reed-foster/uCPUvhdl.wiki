<h2>Step Five: Finishing up the Execute Unit</h2>
<p>Now that the instruction decoder, register file, and ALU have been built, there remains the branch unit. The branch unit calculates the address of the next instruction to be executed by either incrementing the current address, or adding the immediate value decoded by the instruction decoder to the current address.</p>
<p>This is done by using two adders and a multiplexer; the input to the multiplexer is an and of the ALU comparison result and the "is_branch" signal:</p>
<pre>library ieee;
use ieee.std_logic_1164.all;

entity branch_unit is
   port (res       : in  std_logic;
         is_branch : in  std_logic;
         imm       : in  std_logic_vector (7 downto 0);
         pc_in     : in  std_logic_vector (15 downto 0);
         pc_out    : out std_logic_vector (15 downto 0));
end branch_unit;
[Previous Step (Register File)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Four:-Register-File)
architecture structural of branch_unit is
   signal pc_in_plus_imm, pc_in_plus_2, imm16 : std_logic_vector (15 downto 0) := (others => '0');
   
   component adder is
      generic(dwidth : positive);
      port (a : in  std_logic_vector (dwidth-1 downto 0);
            b : in  std_logic_vector (dwidth-1 downto 0) := (dwidth-1 downto 2 => '0') & "10";
            s : out std_logic_vector (dwidth-1 downto 0));
   end component;
   
begin
   
   pc_out <=   pc_in_plus_imm when (is_branch = '1' and res = '1') else
               pc_in_plus_2;

   --pc + imm
   imm_add0 : adder generic map(dwidth => 16)
                       port map(a      => pc_in,
                                b      => imm16,
                                s      => pc_in_plus_imm);

   --pc + 2
   inc2_add0 : adder generic map(dwidth => 16)
                        port map(a      => pc_in,
                                 b      => open,
                                 s      => pc_in_plus_2);
   imm16 <= (15 downto 8 => imm(7)) & imm;
end structural;
</pre>
<p>The resulting "pc_out" signal is then inputted into the instruction fetch unit's "pc_in" input, and replaces the value in the program counter before the next instruction is fetched.</p>