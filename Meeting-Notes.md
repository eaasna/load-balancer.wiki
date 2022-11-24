## Date 24.11.2022, Participants: @eaasna, @SGSSGene
 - Discussed the valik <-> stellar structure
   -> Get something running and gather experiences and feels for the planned system
 - Current architecture design of single architecture
   1. Valik + Loadbalancer -> can call stellar via `system(...)`
   2. Stellar
   3. Match consolidator
 - We spawn a new stellar process in valik for each cart being processed (for now)
 - We can put temporary files into /tmp or some ramdisk to avoid writing to disk
    -> this probably doesn't work for stellar output, because it is to much.


ToDo:
 - `valik split` write out additional fasta files (for stellar to consume)
 
