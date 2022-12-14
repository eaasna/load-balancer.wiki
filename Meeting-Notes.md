## Date 14.12.2022, Participants: @eassna, @marehr, @SGSSGene
Topic: state of dream stellar
 - dream stellar: what are the improvements?
    - fixing bug for concurrence access (some threading issue)
![whiteboard](https://user-images.githubusercontent.com/456045/207612702-cc92476d-3368-44b4-8d14-7c9ac3e911d0.png)
 - separating stellar and valik+load-balancer sounds interesting to everyone.
 - Output of stellar in a concurrent environment is not deterministic.
 - use https://github.com/marehr/dream_stellar - master branch
 


## Date 08.12.2022, Participants: @eaasna, @SGSSGene
 - Discussed dream_stellar email from marcel → decided to wait for a meeting
 - @eaasna: finished splitting, it is a new subcommand `valik split` which allows splitting sequence files into partial overlapping segments
 - @eaasna: is still working on match consolidation
 - @SGSSGene: was lazy, didn't do his stuff, look at meeting from 01.12.2022 → promise to them next week.
 Ideas what do we want?:
  - We want a system with following flow: reads → valik filters → stellar aligns → gff output
    We want to make it possible to run these on multiple machines (distributed workflow) in a concurrent manner.
    Main target is: run valik(prefilter) on one machine, load balance its result, run alignment on multiple machines.
  
```
                     → dream stellar → gff output
    input → valik                                  → consolidated → single gff output
                     → dream stellar → gff output
```


    
   


 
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
 
