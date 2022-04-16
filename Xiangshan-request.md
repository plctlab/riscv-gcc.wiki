riscv-gcc中微架构Microarchitectures记录：

1. [riscv-cores.def](https://gcc.gnu.org/git/?p=gcc.git;a=blob_plain;f=gcc/config/riscv/riscv-cores.def;hb=HEAD)

   该文件中通过`RISCV_CORE(CORE_NAME, ARCH, MICRO_ARCH, TUNE_INFO)`接口来定义CPU架构

CORE_NAME为核心名称，ARCH定义为该CPU支持的RISC-V扩展，MICRO_ARCH是决策调度核的名称，TUNE_INFO定义了cost_model的细节（转3）

这里我们需要知道香山处理器的核心名称，以及支持的RISC-V扩展，还有香山处理器的cost_model

2. [riscv-opts.h](https://gcc.gnu.org/git/?p=gcc.git;a=blob;f=gcc/config/riscv/riscv-opts.h;h=929e4e3a7c5e07225d9d3afea2b34063cd71ad75;hb=HEAD)

   该文件中`riscv_microarchitecture_type`定义了微架构的类型，目前仅包含generic与sifive_7两类

3. [riscv.cc](https://gcc.gnu.org/git/?p=gcc.git;a=blob;f=gcc/config/riscv/riscv.cc;h=6885b4bbad2b9f7448054d8f82fb6b6001a0efbf;hb=HEAD)

   该文件中`riscv_tune_param`结构体用于定义特定CPU的cost_model，用来进行流水线优化，该结构需要定义fp_add,fp_mul,fp_div,int_mul,int_div,issue_rate,branch_cost,memory_cost,slow_unaligned_access九种类型的cost.

将定义好的cost_model保存在`riscv_tune_info`结构中

4. [riscv.h](https://gcc.gnu.org/git/?p=gcc.git;a=blob;f=gcc/config/riscv/riscv.h;h=8a4d2cf7f85a8945b1ba6215690ce927e69fb624;hb=HEAD)

   该文件定义了-mtune操作，对`riscv_microarchitecture`进行了设置，针对不同架构可以进行特定的优化

5. [riscv.md](https://gcc.gnu.org/git/?p=gcc.git;a=blob;f=gcc/config/riscv/riscv.md;h=b3c5bce842a4133fde21e9336eb59bc7a8a04f69;hb=HEAD)

   该文件定义了需要处理tune的微架构，具体实现在对应的`架构名.md`中，例如sifive-7.md

6. [sifive-7.md](https://gcc.gnu.org/git?p=gcc.git;a=blob;f=gcc/config/riscv/sifive-7.md;h=526278e46d492dbf9b040fdbb8ce56fc89f77a8b;hb=HEAD)

   借鉴参考SIFIVE-7定义了两级流水线，对定义的cost_mode操作进行具体的实现