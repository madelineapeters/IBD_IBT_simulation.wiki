![](https://github.com/madelineapeters/stunning-figures/blob/master/Heatmapex.png)

_Early flowering_ ![](https://github.com/madelineapeters/stunning-figures/blob/master/Heatmap.png) _Late flowering_

_Example heatmap visualising clustering of flowering day phenotype across space_

# Overview
We are modelling a sexually-reproducing flowering plant population over 500 generations. Currently, 15 loci are recorded for each individual: five loci controlling flowering time and ten unlinked, neutral loci. A parental population is established by randomly assigning flowering time alleles and neutral alleles to  parental plants. Positions in space are then randomly assigned. Prior to reproduction, a mating probability matrix is produced using both distance and flowering schedules. Offspring populations were produced using mating probabilities and Mendelian inheritance. 

A number of parameters can be chosen for a particular parameter set, including population size, distance between individuals, variance in flowering time, the effect of distance and flowering time on mating probabilities, the presence and rate of mutation, spacing of individuals on a square grid or torus, the number of unlinked neutral loci to track and the number of loci under selection (as well as the type of selection acting at these loci (e.g., directional, stabilising).

Current runs explore the effects of distance, IBD alone vs. IBD and IBT, flowering time variance and torus vs. non-torus. Future runs will include fitness and mutation.

# Statistics
## Spatial autocorrelation
Tests for spatial autocorrelation allow us to ask the question 'How correlated is a variable with itself in space?' In other words, are individuals more similar to their nearest neighbours than they are to individuals are relatively far from them in terms of distance. One way to test for spatial autocorrelation is the Mantel Test. A standard Mantel Test uses two matrices, which represent pairwise distance between individuals within a population for two 'traits'. Thinking about space, one of these matrices is usually related to physical distance between individuals (e.g., Euclidean distance). The other matrix can then be a separate measure, such as genetic distance. For our purposes, we are interested in the spatial autocorrelation of neutral loci both across both geographic and temporal space and the spatial autocorrelation of flowering time phenotype across geographic space.

Because we can consider distance between individuals on three axes (x, y and flowering time), we are running spatial autocorrelation tests for neutral loci either in two dimensions or three. For our 2D Mantel Tests, the spatial distance matrix is made from the Euclidean (x,y) distances between individuals. For our 3D Mantel Tests, Euclidean distance is again used; however, geographic distance is compressed into a single variable (Euclidean distance) (z) and the second variable is time (t).

With this approach, we are currently employing the following Mantel Tests:

1. 2D Mantel for neutral loci
2. 2D Mantel for flowering day phenotype
3. 3D Mantel for neutral loci

## Pairwise Fst
Another way to understand the genetic structure of the population is to consider each individual as a 'population', in which each locus functions as an 'individual'. This method allows us to compare two individuals, consider how similar they are at each locus, and translate this degree of similarity into Fst. We can do this repeatedly for the entire population to give us an average pairwise Fst. If genetic variation is held mostly between individuals, rather than within an individual, then this potentially indicates linkage disequilibrium, as alleles at unlinked loci may tend to be found in particular associations more often than would be expected at random for given allele frequencies.

## Allele variance and frequency at neutral loci
Sewall Wright pioneered the idea of 'isolation-by-distance' (IBD) and within his work lays out an idea for how allelic variance at a given population size should be affected under IBD. As IBD increases, individuals are part of an increasingly smaller genetic neighbourhood (i.e., their available number of mates decreases), and we may expect fixation of alleles within pockets of the larger population. While allele frequencies within these pockets may fix, which alleles fixes at a particular locus within each cluster should reflect its starting allele frequency. So if a locus starts with alleles frequencies of p = q = 0.5, we would expect fixation at the locus to occur for opposite alleles in roughly equal frequency. 

So why does this sort of structuring matter? Well, in populations of small enough size and without IBD, we would expect over time (not considering selection at this point), that each unlinked neutral locus will becomed fixed such that the average allelic variance decreases from a maximum of 0.25 (if all loci are at p = q = 0.5) to a minimum of 0 (if all loci are fixed). However, as we increase population size, it becomes increasingly difficult for drift to lead to the loss or fixation of alleles and we expect average allelic variance to remain closer to its starting value.

Bringing all of this together, we can imagine that by considering allelic variance alone, the influence of IBD and 'isolation-by-time' may essentially great an effective population size that is greater than the true population size. If IBD or IBT alone or together lead to fixation of alleles in small pockets of a larger population, then overall allele frequencies may remain relatively equal, and thus the allelic variance may be similar to a larger, randomly mating population.