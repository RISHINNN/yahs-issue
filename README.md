# yahs-issue
基因组组装时往往因为bam文件问题导致yahs挂载失败
<img width="1648" height="918" alt="1f0b5f1b0124af8d27830b731b957322" src="https://github.com/user-attachments/assets/e31592d7-f55d-435f-91c6-24c28167c808" />
bam文件读取的第一列id 应该是相同的，不应该是/1  /2 这种情况
原因第一是hic文件名称的问题，第二是chromap软件的问题，解决方法很简单samtools view -bh -u -F0xF0C -q10 aligned.bam | bedtools bamtobed | awk -v OFS='\t' '{$4=substr($4,1,length($4)-2); print}' > aligned.bed
转化成bed文件后用bed 文件替代bam文件运行yahs即可
当然chromap也可以直接生成bed
