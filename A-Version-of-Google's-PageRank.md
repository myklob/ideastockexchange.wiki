Traditional web search results rely on Google's PageRank algorithm, which measures the number of links to a website to determine its quality. However, this method can be manipulated and influenced by propaganda. ReasonRank, an adaptation of Google's PageRank Algorithm, addresses these limitations by evaluating the strength and validity of individual arguments within a pro/con forum.

ReasonRank adjusts the algorithm to count both the quantity and quality of reasons to agree or disagree, along with their corresponding sub-arguments. This allows for more persuasive arguments to be assigned greater importance, similar to how PageRank assesses the quality of links by the number and quality of links to their sub-links.

We can use ReasonRank to evaluate specialized pro-con arguments that address whether an argument would necessarily strengthen or weaken the conclusion, as well as if an argument is verified, logically sound, or significant.

Using ReasonRank in a pro/con forum would be an effective way to evaluate the strength and impact of individual arguments, ensuring evaluations are objective, transparent, and reliable. To further enhance the process, user feedback (votes) can be incorporated to refine the scores over time and ensure the strongest arguments rise to the top.

ReasonRank, in combination with user feedback and open discussion, has the potential to revolutionize the way we evaluate arguments and make decisions.

# Variables Need to Program Reason Rank: 
1. M (M_pro and M_con): The adjacency matrix for arguments where M[i, j] represents the link from argument j to argument i for pro and con arguments, respectively. he adjacency matrix is a fundamental concept in graph theory, which is also used in Google's PageRank algorithm.
2. M_linkage_Pro and M_Linkage_Con: The adjacency matrices for argument-to-conclusion linkage, where M_linkage_Pro[i, j] and M_linkage_Con[i, j] represent the link from linkage argument j to pro or con argument i, respectively.  These matrices help determine how strongly each argument is connected to the overall conclusion.
3. uniqueness_scores_Pro and uniqueness_Scores_con: A vector containing the uniqueness scores for arguments.
4. initial_scores_Pro and initial_scores_con: A vector containing the initial scores for arguments.
5. num_iterations: The number of iterations for the algorithm to run (default is 100, but we can have a separate pro/con argument that it should be different and track its score).
6. d: The damping factor, a float value between 0 and 1 (default is 0.85).
7. N: The number of main arguments (separate for pro and con arguments).
8. v: A vector containing the argument scores at a specific iteration (separate for pro, con, and linkage arguments).
9. M_hat: The modified adjacency matrix for arguments, which includes the damping factor (separate for pro, con, and linkage arguments).
10. adjusted_v: The final adjusted argument scores, considering the linkage and uniqueness scores (separate for pro and con arguments). 

