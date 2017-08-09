## Step Four: Register File
The register file is a small block of very fast memory located close to the execution hardware. The register file in the muCPU has 8, single byte registers.

Because the register file behaves as a block of memory, VHDL code for it is relatively simple:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity register_file is
   port (opA_addr   : in  std_logic_vector (2 downto 0);
         opB_addr   : in  std_logic_vector (2 downto 0);
         write_data : in  std_logic_vector (7 downto 0);
         write_addr : in  std_logic_vector (2 downto 0);
         write_en   : in  std_logic;
         clk        : in  std_logic;
         opA        : out std_logic_vector (7 downto 0);
         opB        : out std_logic_vector (7 downto 0);
         r7         : out std_logic_vector (7 downto 0));
end register_file;

architecture behavioral of register_file is
type arry_type is array (7 downto 0) of std_logic_vector (7 downto 0);
signal reg_dat: arry_type := (others => "00000000");
begin
   store: process(clk, reg_dat, write_en, write_addr, write_data)
   begin
      if (rising_edge(clk)) then
         if (write_en = '1') then
            reg_dat(to_integer(unsigned(write_addr))) <= write_data;
         end if;
      end if;
      reg_dat(0) <= "00000000";
   end process;

   opA <= reg_dat(to_integer(unsigned(opA_addr)));
   opB <= reg_dat(to_integer(unsigned(opB_addr)));
   r7  <= reg_dat(7);

end behavioral;
```
In order to store data, this register-file implementation uses an array of `std_logic_vectors`, much like that of a random access memory. Each element of the array is accessed by converting the address to an integer with `to_integer(unsigned(address))`.
To improve speed of execution, both operands are loaded simultaneously, hence the `opA` and `opB` outputs (op is short for operand in this case). On the rising edge of the clock when `write_en` is high, the data in `write_data` is written to the register at the location specified by `write_addr`. The line `reg_dat(0) <= "00000000";` clears the zero register after any write to the register file. This is done because the design of the processor specifies that the first register is a "zero" register; its output is always 0. `opA` and `opB` are updated whenever the inputs `opA_addr` and `opB_addr`, the addresses for the two registers, are updated.

[Previous Step (Fetching, Decoding Instructions)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Three:-Fetching,-Decoding-Instructions) | [Next Step (Finishing up the Execute Unit)](https://github.com/reed-foster/uCPUvhdl/wiki/Step-Five:-Finishing-up-the-Execute-Unit)
