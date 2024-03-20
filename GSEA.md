**Steps taken to perform GSEA using R**
1. Downloaded the ranks of mesenchymal and immunoreactive genes from [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
2. Downloaded the genesets from [Bader lab](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/). I used the gene set titled [Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt).
3. Then I followed the steps noted to [run GSEA using R](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html).
4. I set `run_gsea <- FALSE` to `TRUE `
5. I skipped step 5.3 from the instructions as I had manually downloaded the latest pathway definition file. 
6. Lastly, I ran GSEA using the required parameters from the Journal entry(i.e maximum geneset size of 200, minimum geneset size of 15
and gene set permutation set to 1000)

