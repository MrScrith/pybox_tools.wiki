# Analysis of the bytecode building for some instructions:

### How to handle instructions with one input (destination):
INC, SINC, DEC, SDEC, SET1, SETN, SET0

* Destination is a register ( +0 )
* Destination is a variable:
  * If Variable is at index 1: 
    * Use SET1 to set GP8 to 1 (+1)
  * If Variable is at index >1 
    * Use SET to set GP8 to literal value (+2)
  * Add stack value to value in GP1 (+1)
  * Copy ALUOUT to MemAddress (+1)
* Perform Action (+1)

# How to handle Instructions with two inputs (A and B):
ADD, SADD, SUB, SSUB, MUL, SMUL, DIV, AND, OR,

* A is a register ( +0 )
* A is a variable:
  * If Variable is at index 1: 
    * Use SET1 to set GP8 to 1 (+1)
  * If Variable is at index >1 
    * Use SET to set GP8 to literal value (+2)
  * Add stack value to value in GP1 (+1)
  * Copy ALUOUT to MemAddress (+1)
  * If B is a variable then copy MemData to GP7
* If B is a register (+0)
* If B is a Variable... same procedure as for A 
* Perform Action (+1)