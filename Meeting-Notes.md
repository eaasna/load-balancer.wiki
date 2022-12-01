## Date 01.12.2022, Participants: @eaasna, @SGSSGene
  - Discussing PRs
  - Integrate load balancer to valik, at the end
    -> should be activated by a special flag
  - copy quard_queue.hpp to valik.
  - could add the load balancer as an extra argument to local_prefilter function: https://github.com/eaasna/valik/blob/master/include/valik/search/local_prefilter.hpp
  - add sequence names and the sequence itself to the cart_queue. (@SGSSGene)
  - integrate lambda to local_prefilter (@SGSSGene)
  - splitting (@eaasna)
  - match consolidation (@eaasna)
  
  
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
 
