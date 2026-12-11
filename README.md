# Awesome-AMP-Design
A list of articles and available codes of designing antimicrobial peptides (with comments).

🧊 **Last Update** 26-12-11

❗**NOTE**: All comments below are personal opinions. Issues and discussions are welcome via github or emailing me at dongruihan_at_stu.pku.edu.cn

## Contents

- [Preprints](https://github.com/ruihan-dong/Awesome-AMP-Design?tab=readme-ov-file#preprints)

### 2026
- [Comprehensive works](https://github.com/ruihan-dong/Awesome-AMP-Design?tab=readme-ov-file#comprehensive-works-with-comments)
- [Review](https://github.com/ruihan-dong/Awesome-AMP-Design?tab=readme-ov-file#review)
- [Generators](https://github.com/ruihan-dong/Awesome-AMP-Design?tab=readme-ov-file#generators)
- [Predictors](https://github.com/ruihan-dong/Awesome-AMP-Design?tab=readme-ov-file#predictors)

### 2025
- [Comprehensive works](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/2025.md#comprehensive-works)
- [Review](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/2025.md#review)
- [Generators](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/2025.md#generators)
- [Predictors](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/2025.md#predictors)

### Before 2025
- [Comprehensive works](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/before2025.md#comprehensive-works)
- [Review](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/before2025.md#review)
- [Generators](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/before2025.md#generators)
- [Predictors](https://github.com/ruihan-dong/Awesome-AMP-Design/blob/main/before2025.md#predictors)


## Preprints

- *Protein language model classification of microbial and viral small proteins uncovers phage antimicrobial peptides and entericidins (**bioRxiv 2026** | [code](https://github.com/bfremin-igi/PhageMiniProt))*
  - I've been always thinking about the viral proteome (especially phage) would be next resource of mining AMPs. Now here it comes.
  - Not much experimental validation on mined AMPs.

- *Mining antimicrobial peptides across Earth’s isolated microbiomes via an integrated computational-experimental framework (**bioRxiv 2026** | [code](https://github.com/HUST-NingKang-Lab/SPEAR))*
  - Proposed *MicroGrad* for automated MIC readouts in 4h.

- *Evolutionary Design of Membrane-Lytic Antimicrobial Peptides with Mixture of Experts (**bioRxiv 2026** | [code](https://github.com/ComputBiophys/AMPainterV2))*
  - 🎈 Our latest work AMPainterV2. Directly designing membrane-lytic AMPs using GAIL.
  - MoE assists in integrating insertions and deletions for evolving AMPs from random sequences.
  - Miniaturize AMPs with the deletion-only model.

- *Effects of sequence splitting and negative-set selection on antimicrobial peptide prediction (**bioRxiv 2026** | [code](https://github.com/xiaoniao007-debug/amp-bench-audit))*
  - Benchmarking works have become easier in this era.

- *Designing antimicrobials with programmable mechanism and safety (**bioRxiv 2026** | [code](https://github.com/szczurek-lab/OmegAMP))*
  - Controllable generation, but still relying on physicochemical properties.
  - OmegAMP model (published in TMLR) with more complete experiments.

- *PathoMIC: A Benchmark for Cross-Species Antimicrobial Peptide Activity Prediction (**arXiv 2026**)*
  - Add semantic representation of pathogens.
    
- *Assessing the translation of AI-prioritized genome-derived peptide fragments into validated antimicrobial candidates (**bioRxiv 2026**)*

- *Proteome-Scale Mining and Multi-Objective Prioritization of Encrypted Antimicrobial Peptides with Experimental Validation (**bioRxiv 2026**)*

- *Ancient human mitochondrial genomes encode antimicrobial peptides (**bioRxiv 2026**)*

- *AIGCRS-AMP30: AI Framework for Antimicrobial Peptide Generation, Classification, Regression, and Selection (**Research Square 2026** | [code](https://github.com/jieluyan/AIGCRS-AMP30))*

- *AMPBench-MT: A Homology-Controlled Benchmark for Antimicrobial Peptide Potency, Spectrum, and Safety Prediction (**arXiv 2026** | [code](https://huggingface.co/datasets/ZihengZhou06/AMPBench-MT))*
  
- *AllTheBacteria: a community resource empowers biology and discovers novel peptide antibiotics (**bioRxiv 2026**)*
- *Pathogen context reshapes antimicrobial peptide generation (**bioRxiv 2026**)*

- *MP2D: Constrained Monte Carlo Tree-Guided Diffusion for Multi-Objective Protein Sequence Design (**arXiv 2026**)*

- *ProDCARL: Reinforcement Learning-Aligned Diffusion Models for De Novo Antimicrobial Peptide Design (**arXiv 2026**)*

- *A Conditional Variational Autoencoder with QSAR-Guided Surrogate-Weighted Fine-Tuning and Cross-Entropy Optimization for Targeted Antimicrobial Peptide Generation (**bioRxiv 2026** | [code](https://github.com/Ismaelcasku/cvae-protgpt2-amp))*

- *Modification-aware AI enables terminal chemical modifications for peptide design and discovers potent antimicrobials (**bioRxiv 2026** | [code](https://gitlab.com/joy1314bubian/capamp))*
  - N/C-terminal amidation is the simplest modification to be designed. However, this may be the first paper to work on it.
  - The generation works mentioned in the introduction are outdated, lacking many representative studies.
  - Experiments are abundant, but the texts are long and just list the results.

- *XAMP: debiased dual-engine AI framework enables global discovery of antimicrobial peptides from deep-sea microbiomes (**bioRxiv 2025** | [code](https://github.com/Li-Lab-SJTU/XAMP))*
  - A new source (deep sea microbiome).

- *Integrative Multi-Scale Sequence–Structure Modeling for Antimicrobial Peptide Prediction and Design (**bioRxiv 2026** | [code](https://github.com/jiayili11/multi-amp))*
  - I've always wondered why many people are so fond of adding structural encoding for AMPs...

- *A global deep-sea small protein atlas reveals a reservoir of noncanonical antimicrobial peptides (**bioRxiv 2025**)*
    - A mining work with highlights in new proteome sources. MIC results are not impressive, with lots of >125.
    - Interestingly, the author concludes the intracellular mechanism of their mined AMPs instead of membrane-disrupting. On the one hand, it’s really ‘unconventional AMPs’ as a new finding. On the other hand, the main advantage of AMPs is their low likelihood of inducing resistance, which is due to the membrane-lytic mechanism. So what is the advantage of non-lytic AMPs?

- *ClsDiff-AMP30: Generating Antimicrobial Peptides by a Classifier Guidance Noise Predictor (**bioRxiv 2025** | [code](https://github.com/jieluyan/ClsDiff-AMP30))*

- *PepCompass: Navigating peptide embedding spaces using Riemannian Geometry (**arXiv 2025**)*

- *A deep reinforcement learning platform for antibiotic discovery (**arXiv 2025**)*
    - ❓“However, reinforcement learning has not yet been applied for antibiotic design”——RL has been widely used in small molecule design. For AMP generation, SeqGAN (essentially RL) has been used in several models, and RR-ADS (*J Med Chem 2025*) was published before my AMPainter (*Adv Sci 2025*). AMP-Designer also used RL to fine-tune the peptide generation model, which has been cited by them.
    - APEX model itself is a MIC regressor. However, in this article they retrained a binary classifier ApexMIC for AMPs with high and low MIC. Why don’t they use regressor as rewards directly?
    - The exp. success rate is great (100%), even though there were still lots of screening rules.
    - I was confused by the supplementary figures 10-13 since these figs were not referred in the manuscript. They can only show the limitation of predicted MIC values.
 
- *PepSeek: Universal Functional Peptide Discovery with Cooperation Between Specialized Deep Learning Models and Large Language Model (**bioRxiv 2025**)*
    - Using general LLM like DeepSeek to predict MIC is beyond my recognition… As observed from Fig 2g, it’s true that the PCC value of proposed model is higher than other models, but all the predicted values are integers. Is that what we need?
    - Reward function of reinforcement learning model is really complex. How can we define the optimal value of each physicochemical property?
    - Experimental sections are for AMPs rather than different kinds of functional peptides.
      
- *Predicting and generating antibiotics against future pathogens with ApexOracle (**arXiv 2025** | [code](https://github.com/DragonDescentZerotsu/ApexOracle))*
    - An upgrade of their APEX MIC predictor, with strain genome and text.

- *ProtFlow: Fast Protein Sequence Design via Flow Matching on Compressed Protein Language Model Embeddings (**arXiv 2025**)*
    - A flow-matching generative model with AMP generation as a task.

- *Proteasome-derived antimicrobial peptides discovered via deep learning (**bioRxiv 2025**)*

- *Design of multimodal antibiotics against intracellular infections using deep learning (**bioRxiv 2024** | [code](https://gitlab.com/machine-biology-group-public/apex_duo))*
    - Multimodal represents cell-penetration and AMP - Did they consider that many known AMPs are already cell-penetration peptides?
    - The training set of cell-penetration predictor is weird - added toxic peptides into the negative set
    - I like Fig. 4A because it’s direct to see residues that contributed to antimicrobial activity as well as toxicity. Btw, the x-axis label should be F1A instead of A1F (same for other sites)


## Comprehensive works (with comments)

*in silico* mining/generation + *in vitro/in vivo* validations

- *Deep ensemble-driven mining of human antimicrobial encrypted peptides for antiinfective therapy (**Commun Biol 2026** | [code](https://zenodo.org/doi/10.5281/zenodo.24000479))*
  - A big ensemble network. ❓ Best MIC 62.5 or 125 μg/mL.

- *Machine Learning-Driven Rational Design of Pardaxin Variants With Selective Antibacterial Activity (**ChemMedChem 2026**)*
  - The title has been changed to be more concentrated.
  - ESMC embedding and PCA are just for analysis.
    
- *Population-scale identification of gut commensals that antagonize antibiotic-resistant pathogens (**Cell Host Microbe 2026**)*
  - AMP as a case from *F. prausnitzii*. Some MICs were lower than 1 uM.

- *miProbe: microbial peptide repository of biological embeddings (**Nat Commun 2026** | [server](https://www.biosino.org/iMAC/miProbe/))*
  - AMP as a case for microbial peptide search.
    
- *Surrogate-guided self-play Monte Carlo tree search for antimicrobial peptide sequence optimization and in vitro antibacterial assessment (**Brief Bioinformatics 2026** | [code](https://github.com/ncubiomedlab/SGSP-MCTS))*
  - Using protein-peptide docking to validate AMP should be excluded in all AMP studies.

- *Mapping the Tibetan Plateau microbiome across ecosystems provides a resource for biodiscovery (**Nat Microbiol 2026**)*
    - New resources. Mining AMPs, CRISPR-Cas systems, and plastic-degrading enszymes, which are all popular mining targets.

- *De novo design of lipopeptides with antimicrobial potency enabled by a chain-as-prompt deep learning framework (**Nat Commun 2026** | [code](https://github.com/Kaxunka/AMLP))*

- *SMILES-Based Deep Learning Enables Discovery of Chemically Modified Ultrashort Antimicrobial Peptides (**J Med Chem 2026** | [code](https:///github.com/hugangao/SMAMP))*
  - Only focusing on short peptides when considering modifications is a good point. 

- *Mechanism-Guided Antimicrobial Peptide Design through Membrane-Surface Fingerprinting and Graph Diffusion (**J Chem Inf Model 2026** |[code](https://github.com/NHNQNHNQ/membrane-masif) [code](https://github.com/NHNQNHNQ/PepGraph-Diffusion))*
  - - Developing Membrane-MaSIF for peptide-membrane interaction matching is a good approach in theory, regardless of the gap between the lipid bilayer model and real complex bacterial membranes. Meanwhile, the accuracy of peptide structural modeling is also crucial, since peptide structure may change in the membrane environment.
  - Unfortunately the design case is optimization from known peptides. No mechanism validation is shown beyond MIC tests. It’s hard to say whether the AMP is targeting the outer membrane.

- *AI agent-based discovery of antimicrobial peptides against multidrug-resistant gram-negative bacterial infection (**Eur J Med Chem 2026**)*
  - Targeted peptide design.

- *Redundancy-aware AI-guided discovery and experimental validation of antimicrobial peptides for infected wound treatment (**Eur J Med Chem 2026** | [code](https://github.com/YXYDYB/PepMutation))*
    
- *A Closed-Loop Multimodal AI Framework for Discovering Surface-Active Antimicrobial Peptides (**Langmuir 2026**)*
  - The core in framework is screening, instead of generation.

- *Computational design of antimicrobial peptide nanopores (**Nat Chem Biol 2026**)*
  - The preprint was posted on bioRxiv 4 years ago. It's published after adding animal tests.
  - It's interesting to extract the design guidelines for self-assembly pore-forming AMPs.

- *Discovery of potent low-toxicity antimicrobial peptides through diffusion modeling (**Nat Commun 2026**| [code](https://github.com/IBPA/ARCADIAMP))*
  - Generative model is based on EvoDiff-D3PM.
  - Use TI (LC50/MIC) as the training objective.
  - 1 us MD shows Arcinin can insert into the membrane.
  
- *Deep learning reveals antimicrobial peptides within prions (**Nat Microbiol 2026**)*
  - An interesting source.
  
- *Dual-objective protein language model for discovery of non-hemolytic antimicrobial peptides from the bee-melectin sequence space (**Chem Eng J 2026** | [code](https://github.com/leofossilis/AMP_ML_data))*
  - Nothing special for ML part but screening the truncated library of a peptide.

- *De Novo Design of Membrane-Targeting Antimicrobial Peptides Against Gram-Negative Bacteria Using a Generative Artificial Intelligence Framework (**Adv Sci 2026** | [code](https://github.com/JingxiaoYu1230/GenMTAMP))*
  - “Targeting the Gram-negative bacterial outer membrane” should be an innovative point, but their results do not support that at all.
  - Their so-called “targeting of the outer membrane” is based entirely on physicochemical properties, but there is no evidence that these properties are directly related to the mechanism.
  - Also, the experiments cannot validate the generated AMPs targeting the Gram-negative outer membrane. MIC indicates inhibiting G- bacteria, and microscopy with PI staining indicates membrane targeting. However, they didn’t test MICs against G+ bacteria, and some results in the SI show that MTAMP003 and 004 have the same level of inhibition against G+ and G- bacteria. If no selectivity is shown, what’s the advantage of this specified targeting? Meanwhile, PI is a fluorescent dye for inner membrane disruption. No experiment is for the outer membrane.
  - The membrane composition used in MD simulations is the inner membrane of G- bacteria. At least they can use a simplified outer membrane model with LPS. The first step in their proposed mechanism (Fig. 9g) is that AMP attaches to LPS, but no experimental proof for it in the article. This makes sense from a charge perspective, but it requires at least some experimental or simulation results to confirm.
  - The only thing I can praise is Fig. 3g.

- *A generative artificial intelligence approach for peptide antibiotic optimization (**Nat Mach Intell 2026** | [code](https://github.com/Yimeng-Zeng/APEXGo))*
  - ApexGO for AMP optimization. A rationale approach (VAE + BO) for optimization in latent space.
  - "85% ground-truth experimental hit rate and a 72% success rate in enhancing antimicrobial activity" - Actually, 85% hit rate is not exactly good because the starting point has already been AMPs, and it means that 15% optimized peptides become inactive. A 32-fold improvement in activity is not particularly impressive, either. For example, our AMPainter model (*Adv Sci 2025*) reported mostly 128-fold. Nevertheless, it's understandable because this work was posted on bioRxiv in 2024.
  - Personally, I expect that they could discuss more from the aspect of computation, e.g., model settings, comparison to baselines, etc. 

- *Deep learning-driven integrated pipeline for de novo design and synthesis of antimicrobial peptides (**npj drug discovery 2026** | [code](https://github.com/jiahuu/AMP-generation))*

- *The Extreme Environment Microbiome Catalog (EEMC): a global resource for microbial diversity and antimicrobial discovery (**Nat Commun 2026** | [code](https://github.com/BGI-METAI/Metagenome-AI))*
  - Novel and large enough genome sources. The activity of mined AMPs are not good. 

- *Biochemical-knowledge-driven machine learning pipeline for generating potent antimicrobial peptides (**Brief Bioinformatics 2026**)*
  - Generated sequences looks very similar. 

- *Engineering Antimicrobial Peptides via Motif Assembly for Combating Multidrug-Resistant Pathogens (**J Med Chem 2026**)*
  - The pipeline of aligning back is similar to a previous paper. 

- *CAMPER: mechanistic artificial intelligence for designing peptides that target MRSA persisters (**Nat Commun 2026**)*
  - Traditional machine learning models with lots of experiments. Persister is a good target.
  - Waiting for the formal published version with a right Fig 1. 

- *De Novo Multi-Mechanism Antimicrobial Peptide Design via Multimodal Deep Learning (**Adv Sci 2026** |[code](https://github.com/haifangong/M3CAD))*
  - Overall, I think the published version is significantly better than its preprint, with more validated peptides and mechanism experiments. However, I must say that when a study's design is not elegant enough, it often has to publish through sheer volume of work.
  - Emphasizing the importance of 3D structures of peptides in models is not a good view — I think the authors also know that because they give a good positioning of AF2 structures in the discussion. Voxel-based encoding is an interesting approach, but it doesn’t reach its full potential on common canonical peptides. Helix or loop cannot provide much information for AMPs.
  - The authors should be careful about their labels, especially the mechanism and toxicity: we have reviewed the membrane-related annotations in DBAASP. Unfortunately, much of them cannot provide actual experimental validation of mechanisms, and that’s the reason why we curated [MemAMPdb](http://www.songlab.cn/MemAMPdb/) manually. As for the toxicity, the authors labeled peptides without toxic annotations as non-toxic. It’s acceptable for negative samples when training a classifier, but this is not rigorous for a database. Lack of experimental data doesn’t mean a peptide is non-toxic.
  - Ablation validation of the generation-regression-classification demonstrated the design pipeline, but it also means that the generator itself is not powerful.

- *FungiGuard: identification of plant antifungal peptides with artificial intelligence (**Genome Biol 2026** | [code](https://github.com/yulab2021/FungiGuard))*
  - We can still see the effect from NBT 2022 in 2026 now ...(Fig 2)

- *Uncovering evolutionarily remote and highly potent antimicrobial peptides with protein language models (**Nat Biomed Eng 2026** | [code](https://github.com/ml4bio/HMD-AMP))*
  - The success rate of 52/62 (84%) is relatively high at the time of their submission. I have to say that things would become out of date after more than 1 year’s reviewing… such as an RF model and machine learning baselines.
  - “57.7% （30/52） validated AMPs had less than 40% sequence identity to their closest training data” - it is not a high proportion, even it’s identity rather than similarity.
  - The authors would like to claim the systemic infectious animal model is unique comparing with other AMP works. However, our elife work also used intraperitoneal infection animal (with *A.baumannii*), and our time of first online is earlier than their submission date.

- *Unlocking the unexplored AMPSphere in marine rare species (**Microbiome 2026**)*

- *Discovery of antimicrobial peptides targeting Acinetobacter baumannii via a pre-trained and fine-tuned few-shot learning-based pipeline (**Nat Commun 2026** | [code](https://github.com/AI-X-explorers/anti_bau))*
    - The subsequent work of *Nat Biomed Eng* 2023, focusing on *A.baumannii*. But the activity level of AMPs on *A.baumannii* are not good.

- *Proteome-Mining and Chemical Activation of Hidden Bioactive Fragments as Antimicrobial Assemblies (**JACS 2026**)*
   - An application of TransSAFP (*Nat Mater 2025*).

- *Identification of antimicrobial peptides from ancient gut microbiomes (**Nat Commun 2026** | [code](https://github.com/ChenSizhe13893461199/AMPLiT))*
  - An application of AMPidentifier (*Microbiome 2025*). 

- *AI-Based D-Amino Acid Substitution for Optimizing Antimicrobial Peptides to Treat Multidrug-Resistant Bacterial Infection (**Adv Sci 2026** |[code](https://github.com/EricwanAR/DAminoMuta))*
    - A great perspective to approach the L/D-peptide issue. Collecting D-peptide data from the literature is a challenging task. The statistic in Fig 2B presents the low efficiency of experimental search well, but I didn’t find the detailed sequence and MIC data of ‘D-scan’ and ‘random’. Are they from the R2 test set?
    - ‘SMILES’ should not be ‘SMILE’ in Fig 2D and in text. ‘SMILE image’ is a strange term because the molecule images are their chemical structures. They can be transformed from SMILES but they are not the images of SMILES strings. Btw, I have always been confused by some works like ImageMol or VideoMol…The structural images aren’t unique for each molecule.
    - Experiments are comprehensive. I think there are two points to improve: 1) The improved stability induced by D-AA was not highlighted. The stability was not tested with HPLC or LC-MS directly. 2) Only 2 L-peptides with top 10 D-variants were measured. Maybe testing 10 L-peptides with their top 1 or 2 D-variants can show the ability of their predictor better.

- *AI-guided precise design of antimicrobial polymers through high-throughput screening technology on an automated platform (**Bioact. Mater. 2026**)*

- *AI agent-based discovery of D-enantiomeric antimicrobial peptides against multidrug-resistant bacterial infection (**Biomaterials 2026** |[code](https://github.com/kangluoyao/PeptiD-Agent))*
  - D-AMP is a good topic with scarce data. However, designing all-D peptides is pretty easy when you already have lots of L-peptides... What's the rationale of using an LLM to design sequences?
  - I'm curious how the author extracted the embedding of D-peptide from ESM2? ESM cannot handle D-peptide. It's just the feature of L-peptide. Again, I don't think it's reliable to predict their activity using LLM.
  - Too redundant figures in Fig. 1. These regression scatter plots can only say their MIC prediction is inaccurate.


## Review

- *Next-generation antimicrobial peptides against drug-resistant bacteria: Molecular mechanisms, AI-assisted design and biomaterials-enabled translation (**Microbiol Res 2026**)*
- *Engineering antimicrobial peptides through the design–build–test–learn framework (**FEMS Microbiology Reviews 2026**)*
- *From code to cure: Harnessing AI for antibiotic discovery and design (**Sci. Transl. Med. 2026**)*
- *Computational Peptide Design: Emerging Concepts in Antibiotics, Immunity, and Evolution (**Annu Rev Microbiol 2026**)*
- *Lab to codes: multimodel advanced AI-driven pipelines to drive antimicrobial peptide design for the post-antibiotic era (**Front. Cell. Infect. Microbiol. 2026**)*
- *AI Prediction of Future Antibiotics: Genome-Predicted Antimicrobial Peptides Are Stained with the Amino Acid Signature of Man-Made Synthetic Peptides (**J Chem Inf Model 2026**)* (Letter)
  - Important opinion.
- *Artificial intelligence catalyzes antimicrobial peptide design (**Synth Syst Biotechnol 2026**)*
- *Machine learning for precision prediction of antimicrobial peptide activity and spectrum (**Biotech Adv 2026**)*
- *Deep learning-driven strategies for the de novo design of membrane-targeting narrow-spectrum antimicrobial peptides (**Chem Eng J 2026**)*
- *Structure, Interactions, and Assembly of Membrane-Active Antimicrobial Polypeptides (**Chem Rev 2026**)*
  - The list isn't very complete in the ML/AI section.

- *Important progress in antimicrobial peptide prediction research in the past five years (**Ana Biochem 2026**)*
- *From generation to validation: Deep generative models for antimicrobial peptide discovery (**Curr Opin Chem Biol 2026**)*
- *Artificial intelligence in antibiotic discovery: Applications, challenges, and future outlook (**Cell Biomaterials 2026**)*
- *Artificial intelligence drives the identification and screening of novel antibiotics and antimicrobial peptides (**Brief Bioinformatics 2026**)*
- *Recent advances in computational antimicrobial peptide discovery through big data, modeling, and artificial intelligence and their interplay in ushering the next golden era of drug development (**Front. Bioinform. 2026**)*
- *Harnessing AI for Antimicrobial Peptide Innovation against Multidrug Resistance (**JACS Au 2026**)*
- *Reviewing the Artificial Intelligence Boost for Accelerating the Development of Novel Antimicrobial Peptides (**J Appl Microbiol 2026**)*


## Generators

- *A Novel Uncertainty-Aware GFlowNet via Hybrid Training Strategy for de novo Antimicrobial Peptides Design (**ICONIP 2026**)*
  
- *MultiPepGen: A conditional generative framework for the de novo design of function-specific antimicrobial peptides (**J Comp Biol Chem 2026** | [code](https://github.com/Anorpe/MultiPepGen))*

- *Controllable generation of predicted non‑hemolytic antimicrobial peptides by multi‑guided latent diffusion (**J Cheminformatics 2026** | [code](https://github.com/a646572837/NHAMP))*

- *Multi-Property Optimization of Antimicrobial Peptides Using Reinforcement Learning and Conditional Independence Regularization (**IEEE TCBB 2026**)*
  
- *Agentic Discovery of Non-Canonical Antimicrobial Peptides with AMPGAN v3 (**ICML 2026 Workshop on Generative and Agentic AI for
Biology** | [code](https://github.com/marszzibros/AMPGANv3))*
 - AMPGAN v3 and PepCraft agent workflow. AMPGAN v3 supports D-AA and some N/C-terminal modifications.
  
- *Harnessing generative AI for predicting and optimizing antimicrobial peptides against drug-resistant infections (**npj Antimicrob Resist 2026** | [code](https://imigitlab.uni-muenster.de/heiderlab/ampgpt2))*

- *PepGen-FB: Multi-functional antimicrobial peptide generation via curriculum learning–guided multi-objective feedback optimization (**Artificial Intelligence Chemistry 2026**)*
  
- *CFlowAMP: Property controllable De Novo AMP design via integrating ESM-2 with conditional flow matching (**J Mol Graph Model 2026** | [code](https://github.com/AILBC/cflowamp))*
  - The code repo is still empty.
- *MAC-AMP: A Closed-Loop Multi-Agent Collaboration System for Multi-Objective Antimicrobial Peptide Design (**ICLR 2026** | [code](https://github.com/CLMFAP/MAC-AMP_v1/))*
  - A computationally conceptual validation using AMP as a case. 

- *CoLPAT-AMP: A Transformer-Based framework for Designing novel antimicrobial peptides with property Awareness and partially controllable length (**Expert Syst. Appl. 2026**)*


## Predictors

❗**NOTE**: I didn’t list all the relevant works here since there are so many AMP predictors. And I’m not working on AMP classifiers.

- *BATTLE-AMP: benchmarking antimicrobial peptide predictors (**Brief Bioinformatics 2026** | [code](https://github.com/szczurek-lab/battleamp-snakemake))*
  - Meaningful benchmark.

- *Structure-aware graph learning links peptide geometry to pathogen-specific antimicrobial potency (**Chem Commun 2026** | [code](https://github.com/erictang-source/GeoMIC))*

- *Musical Peptide: Fragmentation of Musical Protein for AI-driven Bioactive Peptide Discovery Based on a New DeepPepQSAR Pipeline (**Interdiscip Sci Comput Life Sci 2026**)*
  - ❓ ❓

- *A Retrospective Benchmark of Quantitative Antimicrobial Peptide Activity Prediction Tools (**Small Methods 2026**)*
  - Benchmark on MIC regressors.

- *StructAMP: A Residual Multi-Modal Framework for Leakage-Controlled Antimicrobial Peptide Prediction (**IEEE TCBB 2026** | [code](https://github.com/SugarmanTUT/StructAMP/tree/main/StructAMP_GitHub))*

- *A unified framework for potency-oriented AMP discovery via multi-modal learning and guided sequence synthesis (**PLoS Comput Biol 2026** | [code](https://github.com/zhangwy49/Multi-Task-AMP-Discriminator-based-on-Multi-Scale-Feature-Fusion-and-AMP-Generator-Guided-by-MIC))*
  
- *PPsAMP: A Novel Computational Framework for Short Antimicrobial Peptide Identification by Fusing Fine-Tuned Semantic and Physicochemical Features via Cross-Attention (**J Chem Inf Model 2026**| [code](https://github.com/shengxiliu/PPsAMP))*
  
- *tsAMP: a strain-level antimicrobial peptide identification framework based on large language models and pathogen genomic variation (**Front. Microbiol. 2026** | [code](https://github.com/YangLab-BUPT/tsAMP))*

- *PepMCP: A Graph-Based Membrane Contact Probability Predictor for Membrane-Lytic Antimicrobial Peptides (**Bioinformatics 2026** | [code](https://github.com/ComputBiophys/PepMCP))*
  - 🎈Our recent work, focusing on membrane-lytic AMPs.
  - A membrane contact probability (MCP) predictor for peptides trained on large-scale MD simulation data.

- *MAPLE: interpretable deep learning identifies selective antimicrobial peptides using joint evolutionary–physicochemical analysis (**Brief Bioinformatics 2026** | [code](https://github.com/Harkool/MAPLE))*

- *PepAnno: A structure-aware deep learning framework for bioactive peptide prediction, structural visualization, and physicochemical profiling (**PLoS Comp Biol 2026** | [code](https://bis.zju.edu.cn/pepanno/))*
  - The web server looks good.

- *AMP-distillation: A knowledge distillation framework for accurate and efficient antimicrobial peptide prediction (**Comput Biol Chem** | [code](https://github.com/alirezakhorramfard/AMP)*)

- *CARS-AMP: A Simple and Efficient Deep Learning Model for Antimicrobial Peptide Prediction (**J Chem Inf Model 2026** | [code](https://github.com/gxykkk217/CARS-AMP))*

- *KMLEE: A multimodal transformer for antimicrobial-peptide discovery (**Array 2026**)*

- *Prediction of minimum inhibitory concentration of antibacterial peptides using geometric graph networks and dynamic loss functions (**Brief Bioinformatics 2026** | [code](https://github.com/LiJinYu1231/GGN-ABPMIC))*
  - The code repo is empty.

- *A Dual-Model Machine Learning Framework for Interpretable Design and Ensemble Prediction of C‑Amidated Antimicrobial Peptides (**ACS Appl. Mater. Interfaces 2026** | [code](https://huggingface.co/spaces/danghuyle/CAmidPred))*
  - C-amide peptide is a good point. However, it's not a significant difference when using thresholds of 10 or 15 μM... It's even within the range of experimental error.

- *PeptideNet: An Integrative Deep Learning Framework for Predicting Diverse Bioactive Peptides Using Protein Language Model Embeddings (**J Chem Inf Model 2026** | [code](https://github.com/HamzaZahidKhan0345/Peptide-Prediction-using-the-CNN-and-BiGRU))*

- *A Dual Diffusion Model-based Representation Learning Framework for AMPs Classification (**Bioinformatics 2026** | [code](https://github.com/kww567upup/DDM))*

- *ANIA: an inception-attention network for predicting minimum inhibitory concentration of antimicrobial peptides (**Brief Bioinformatics 2026** | [code](https://github.com/SilverGojo4/ANIA))*

- *SGAC: a graph neural network framework for imbalanced and structure-aware AMP classification (**Brief Bioinformatics 2026** | [code](https://github.com/wyxwyx46941930/SGAC))*

- *Motion as a Language: Transformer-Based Classification of Antimicrobial Peptide Conformational Dynamics (**JCTC 2026**)*
  - I'm surprised that this kind of work can be published in JCTC...

- *PepGraphormer: An ESM-GAT hybrid deep learning framework for antimicrobial peptide prediction (**J Cheminformatics 2026** | [code](https://github.com/lincubator/PepGraphormer))*
  
