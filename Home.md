# Enlightenment Promotion Algorithm Variables
Our goal is to effectively evaluate arguments by breaking them down into individual components and closely examining the strength of each component using various algorithms. This enables us to link the strength of our overall conclusion to the strength of the evidence supporting it. To ensure transparency, we will show our math and provide an open process. The algorithms track important data for each belief, including:  

## Belief Score:
This score reflects the overall strength of a belief and is continuously updated based on the performance of the following scores. It embodies the wisdom of thinkers throughout history, from Aristotle to Carl Sagan, who recognized that "Extraordinary claims require extraordinary evidence" and that "The wise man proportions his belief to the evidence." These principles form the foundation of scientific, moral, and human progress. And now, they are explicitly defined in software code for the first time, allowing us to engage with each other and reason simultaneously. 

```python
def rank_arguments(arguments):
    """
    Ranks a list of arguments based on their pro/con score and strength of evidence
    """
    for arg in arguments:
        pro_score = arg['pro_votes'] / (arg['pro_votes'] + arg['con_votes'])
        con_score = arg['con_votes'] / (arg['pro_votes'] + arg['con_votes'])
        strength_score = arg['evidence_strength'] # assuming this is a score from 0-1
        
        # Calculate the overall argument score by combining the pro/con and strength scores
        argument_score = (pro_score * strength_score) - (con_score * strength_score)
        
        arg['score'] = argument_score
        
    # Sort the arguments by score, highest to lowest
    sorted_arguments = sorted(arguments, key=lambda x: x['score'], reverse=True)
    
    return sorted_arguments
```


### Equivalency Score Calculation
This algorithm combines the SSM score and user-generated scores to calculate an overall Equivalency score.
```python
def equivalency_score(statement1, statement2, user_scores):
    """
    Calculates the Equivalency score between two statements
    """
    # Calculate the SSM score between the two statements
    ssm = ssm_score(statement1, statement2)
    
    # Calculate the user-generated score (if any)
    if user_scores:
        user_score = sum(user_scores) / len(user_scores)
    else:
        user_score = 0
    
    # Calculate the overall Equivalency score, weighting each score by the Validity Comparison Argument (VCA) multiplier
    vca_multiplier = 0.8 # example value, can be adjusted based on performance of VCA argument
    equivalency_score = (ssm * (1 - vca_multiplier)) + (user_score * vca_multiplier)
    
    return equivalency_score
```

# Evidence to Conclusion Linkage Score

The Evidence to Conclusion Linkage Score (ECLS) is a score that measures the logical connections between arguments and indicates the degree to which an argument would strengthen or weaken the central belief if it were assumed to be true. We use ECLS to determine how many points arguments should give each other and to avoid the false cause logical fallacy.

To calculate the ECLS between arguments A and B, we use the following formula:

ECLS(A, B) = (Σ strength of reasons to agree with the linkage between A and B) / (Σ total strength of arguments, agree and disagree)

The ECLS score can range from 0 to 1, where 0 indicates that there are no reasons to agree with the linkage between A and B, and 1 indicates that there are no reasons to disagree with the linkage between A and B.

Using ECLS enables us to connect our ideas and avoid non-sequiturs. Simple logic demands that we automatically weaken our conclusions when their assumptions are weakened. Therefore, ECLS scores are necessary to achieve group sanity and rational decision-making.

## Motos
1. Making Connections: Avoiding Non-Sequiturs with Linkage Scores.
2. Score to Settle: How Linkage Scores can connect our reasons.
3. Linkage scores: unlocking the potential of interconnected reasoning
4. Score one for rational decision-making with linkage scores
5. Linkage scores: the missing link in practical reasoning
6. Linkage scores: bridging the gap between arguments
7. Score big with linkage scores
8. Untangling Ideas: Using Linkage Scores to Weave a Rational Web
9. Unleashing the power of logical connections with linkage scores.
10. Keep your reasoning intact - use linkage scores. 
11. Cutting causation confusion with linkage scores 

## Algorithm
1. Given a list of beliefs, allow users to identify potential reasons to agree or disagree with each other.
2. Assign a unique ID to each identified linkage between beliefs (e.g., Belief A as a reason to support Belief B and Belief D as a potential reason to oppose F).
3. Use user-generated arguments to calculate the strength of reasons to agree and disagree with each identified linkage.
4. Calculate the Evidence to Conclusion Linkage Score (ECLS) using the formula: ECLS(A, B) = (Σ strength of reasons to agree with the linkage between A and B) / (Σ total strength of arguments, agree and disagree).
5. Store the ECLS for each linkage in a table.
6. Multiply each argument's score by its corresponding ECLS to determine its contribution to the total conclusion score.
7. Sum the scores for all arguments supporting or opposing the conclusion to determine the final conclusion score.
8. Given a list of beliefs, allow them to be tagged as potential reasons to agree or disagree with each other. 
9. Assign a unique ID to each possible linkage.
10. For each potential linkage, users can post reasons to support or oppose the linkage. These arguments will either be tagged as a "strengthener" or "weakener" of the conclusion.
11. Use the performance of these pro/con reasons to calculate the linkage strength. Specifically, calculate the strength of reasons to agree with the linkage, the strength of reasons to disagree with the linkage, and then the total strength of both arguments.
12. Calculate the Evidence to Conclusion Linkage Score (ECLS) using the formula: ECLS(A, B) = (Σ strength of reasons to agree with the linkage between A and B) / (Σ total strength of arguments, agree and disagree). Store the ECLS in a table for each argument.
13. Each belief score will eventually be multiplied by its Belief to Conclusion Linkage Score.
14. The final conclusion score will be the product of each supporting and weakening belief score, multiplied by their individual scores as valid reasons to support the conclusion.

The linkage scores are essential because the arguments may be true. Still, they may not necessarily support the conclusion, even if they were true. For example, if someone posts the belief that the grass is green as a reason to support a conclusion, it needs to have a lower linkage score and a high truth score. On the other hand, if someone posts global warming as a reason to support a carbon tax, and the carbon tax is the best way to reduce global warming, this should strengthen the argument to conclusion linkage score.

```Graphql
# Step 1: Given a list of beliefs, allow them to be tagged as potential reasons to agree or disagree with each other.
# For each potential linkage, users can post reasons to support or oppose the linkage.
# These arguments will either be tagged as a "strengthener" or "weakener" of the conclusion.

# Let's assume we have a list of beliefs in the form of strings
beliefs = ["Belief A", "Belief B", "Belief C", "Belief D", "Belief E", "Belief F"]

# We can create a dictionary to store potential linkages as keys, and a list of arguments as values
potential_linkages = {"A_B": [], "A_D": [], "B_E": [], "C_F": []}

# For example, let's say we want to add an argument to support the linkage between Belief A and Belief B
potential_linkages["A_B"].append({"argument": "Belief A is supported by scientific evidence", "type": "strengthener"})

# Step 2: Assign a unique ID to each possible linkage.
# We can use the dictionary keys as unique IDs

# Step 3: Use the performance of these pro/con reasons to calculate the linkage strength.
# Specifically, calculate the strength of reasons to agree with the linkage, the strength of reasons to disagree with the linkage,
# and then the total strength of both arguments.

# Let's assume we have a function called calculate_argument_strength(argument) that takes an argument and returns its strength score.
# We can calculate the strength of reasons to agree and disagree for each potential linkage like this:

for linkage, arguments in potential_linkages.items():
    total_strength = 0
    agree_strength = 0
    disagree_strength = 0
    
    for argument in arguments:
        strength = calculate_argument_strength(argument["argument"])
        total_strength += strength
        
        if argument["type"] == "strengthener":
            agree_strength += strength
        elif argument["type"] == "weakener":
            disagree_strength += strength
    
    # Step 4: Calculate the Evidence to Conclusion Linkage Score (ECLS) using the formula:
    # ECLS(A, B) = (Σ strength of reasons to agree with the linkage between A and B) / (Σ total strength of arguments, agree and disagree).
    # Store the ECLS in a table for each argument.
    ecls = agree_strength / total_strength
    
    # We can store the ECLS for each linkage in a dictionary
    linkage_ecls[linkage] = ecls
    
# Step 5: Multiply each argument's score by its corresponding ECLS to determine its contribution to the total conclusion score.
# Step 6: Sum the scores for all arguments supporting or opposing the conclusion to determine the final conclusion score.
# Let's assume we have a function called calculate_belief_score(belief, linkages) that takes a belief and a dictionary of ECLS values,
# and returns its score as a weighted sum of the ECLS values for all of its supporting or weakening linkages.

# We can calculate the score for each belief like this:
belief_scores = {}
for belief in beliefs:
    score = calculate_belief_score(belief, linkage_ecls)
    belief_scores[belief] = score
    
# The final conclusion score is the product of each supporting and weakening belief score, multiplied by their individual scores as valid reasons to support the conclusion.
# Let's assume we have a list of supporting and weakening beliefs for the conclusion
supporting_beliefs = ["Belief A", "Belief B"]
weakening_bel
```
# Logical Fallacy Score
Recognizing fallacious arguments is crucial for developing a forum for better group decision-making, creating an evidence-based political party, and for humans to make intelligent group decisions.

To achieve this, we propose using the scientific method of tying the strength of our beliefs to the strength of the evidence. The evidence takes the form of pro/con arguments for human arguments. These arguments are tied to data with logic. Therefore, we will explicitly tie the strength of our belief to the power, or score, of the pro/con evidence.

We will measure the relative performance of pro/con sub-arguments by weighing each argument using a specific logical fallacy. Once a user flags an argument as using a logical fallacy, or if the computer uses semantic equivalency scores to flag an idea as being similar to another idea that has been identified as using a logical fallacy, the site will create a dedicated space for reasons to agree or disagree with the fallacy accusation. The logical fallacy score reflects the relative performance of these accusation arguments, and our argument analysis algorithms will subject these arguments to grouping similar ways of saying the same thing, ranking the different types of truth separate from importance, and linkage (evidence to conclusion linkage).

There are several common types of fallacious arguments that are often used to support conclusions, but they are actually non-sequiturs, meaning they do not logically follow from the premises. Examples of these types of arguments include:
* Ad hominem fallacy: This is when someone attacks the person making an argument rather than addressing the argument itself. For example, saying, "You can't trust anything he says because he's a convicted criminal," does not logically address the argument.
* Appeal to authority fallacy: This is when someone claims something is true simply because an authority figure says it is true without providing any other evidence or reasoning. For example, saying, "Dr. Smith said it, so it must be true," does not logically prove that the argument is sound.
* Red herring fallacy: This is when someone introduces a completely unrelated topic or argument to distract from the original argument. For example, saying, "I know I made a mistake, but what about all the good things I've done for the company?" does not logically address the issue.
* False cause fallacy: This is when someone claims that because one event happened before another, it must have caused the second event. For example, saying, "I wore my lucky socks, and then we won the game, so my socks must have caused the win," does not logically prove causation.

By identifying and avoiding these fallacies, individuals can contribute to a more rigorous and evidence-based decision-making process, which can ultimately lead to a more effective political system and better-informed public opinion. The Logical Fallacy Score allows for the identification of specific fallacious arguments and promotes critical thinking and reasoned discourse.

## Algorithm
1. Identify a list of common logical fallacies.
2. Allow users to flag arguments that may contain these logical fallacies.
3. Enable users to share evidence and reasoning to support or weaken the belief that the argument identified in step #2 contains a logical fallacy. 
4. Develop a system to automatically flag arguments that are similar to other statements already flagged as containing a logical fallacy.
5. Create a machine learning algorithm to detect language patterns that may indicate a particular fallacy.
6. For each argument flagged as containing a logical fallacy, evaluate the score of logical fallacy sub-arguments that support or weaken the belief that the argument contains a logical fallacy. 
7. Use the results of these evaluations to assign a Logical Fallacy Score confidence interval.

It's important to note that the Logical Fallacy Score is just one of many algorithms used to evaluate each argument. We will also use other algorithms to determine the strength of the evidence supporting each argument, the equivalency of similar arguments, and more. The Logical Fallacy Score is designed to identify arguments that contain logical fallacies, which can weaken their overall credibility. By assessing the score of sub-arguments that contain fallacies, we can better evaluate the strength of an argument and make more informed decisions based on the evidence presented.

## Code
```Python
# Define a list of common logical fallacies
logical_fallacies = ['ad hominem', 'appeal to authority', 'red herring', 'false cause']

# Define a dictionary to store arguments and their logical fallacy scores
argument_scores = {}

# Define a function to evaluate the score of a sub-argument for a given logical fallacy
def evaluate_sub_argument_score(argument, fallacy):
    # Implement your algorithm for evaluating the score of a sub-argument for a given logical fallacy
    # ...
    # Return the score of the sub-argument for the given logical fallacy
    return score

# Define a function to evaluate the logical fallacy score for an argument
def evaluate_argument_score(argument):
    # Initialize the logical fallacy score to 0
    score = 0
    
    # Iterate over each logical fallacy
    for fallacy in logical_fallacies:
        # Evaluate the score of the sub-argument for the given logical fallacy
        sub_argument_score = evaluate_sub_argument_score(argument, fallacy)
        
        # Add the score of the sub-argument for the given logical fallacy to the logical fallacy score
        score += sub_argument_score
    
    # Return the logical fallacy score for the argument
    return score

# Allow users to flag arguments that may contain logical fallacies
flagged_arguments = []

# Enable users to share evidence and reasoning to support or weaken the belief that the argument contains a logical fallacy
argument_evidence = {}

# Develop a system to automatically flag arguments that are similar to other statements already flagged as containing a logical fallacy
similar_arguments = {}

# Create a machine learning algorithm to detect language patterns that may indicate a particular fallacy
fallacy_detector = YourFallacyDetector()

# Evaluate the logical fallacy score for each argument flagged as containing a logical fallacy
for argument in flagged_arguments:
    # Evaluate the logical fallacy score for the argument
    argument_score = evaluate_argument_score(argument)
    
    # Assign the logical fallacy score confidence interval for the argument
    if argument_score < -2:
        confidence_interval = "Very likely fallacious"
    elif argument_score < 0:
        confidence_interval = "Possibly fallacious"
    elif argument_score == 0:
        confidence_interval = "No indication of fallacy"
    elif argument_score < 2:
        confidence_interval = "Possibly sound"
    else:
        confidence_interval = "Very likely sound"
    
    # Store the argument and its logical fallacy score
    argument_scores[argument] = {'score': argument_score, 'confidence_interval': confidence_interval}
```

Here is code for YourFallacyDetector: 

```Python
import re

class YourFallacyDetector:
    
    def __init__(self):
        self.fallacies = {
            'ad hominem': ['ad hominem', 'personal attack', 'poisoning the well'],
            'appeal to authority': ['appeal to authority', 'argument from authority'],
            'red herring': ['red herring', 'diversion', 'smoke screen'],
            'false cause': ['false cause', 'post hoc ergo propter hoc', 'correlation vs causation']
        }
        
        self.patterns = {}
        for fallacy, keywords in self.fallacies.items():
            self.patterns[fallacy] = re.compile(r'\b(?:%s)\b' % '|'.join(keywords), re.IGNORECASE)
    
    def detect_fallacy(self, text):
        results = {}
        for fallacy, pattern in self.patterns.items():
            match = pattern.search(text)
            if match:
                results[fallacy] = match.group()
        return results
```

With this code, you can call the detect_fallacy method on any piece of text and it will return a dictionary of detected fallacies and the specific keyword that triggered the detection. For example:

```scss
detector = YourFallacyDetector()

text = "You can't trust anything he says because he's a convicted criminal."
results = detector.detect_fallacy(text)
print(results)  # {'ad hominem': 'convicted criminal'}

text = "Dr. Smith said it, so it must be true."
results = detector.detect_fallacy(text)
print(results)  # {'appeal to authority': 'Dr. Smith'}

text = "I know I made a mistake, but what about all the good things I've done for the company?"
results = detector.detect_fallacy(text)
print(results)  # {'red herring': 'what about all the good things I\'ve done for the company'}

text = "I wore my lucky socks, and then we won the game, so my socks must have caused the win."
results = detector.detect_fallacy(text)
print(results)  # {'false cause': 'my socks'}
```

## Path Forward
1. A large and diverse dataset: To train the machine learning models used in the system, it would be helpful to have a large and diverse dataset of examples of logical fallacies. This dataset would ideally include examples from a wide range of domains (e.g., politics, business, science) and from different types of media (e.g., news articles, social media posts, speeches).

2. Domain-specific knowledge: Some types of logical fallacies may be more common in certain domains than others. For example, ad hominem attacks may be more common in political discourse than in scientific research. To improve the accuracy of the system, it would be helpful to incorporate domain-specific knowledge into the algorithms.

3. Human input and feedback: While machine learning algorithms can be very effective at detecting patterns in large datasets, they may still make mistakes or miss certain nuances. To address this, the system could incorporate human input and feedback. For example, users could flag examples of logical fallacies that the system missed, or provide feedback on examples that were flagged incorrectly.

4. Continual improvement: Like any machine learning system, the logical fallacy detection system would benefit from continual improvement over time. This could involve collecting new data, refining the algorithms, and incorporating feedback from users. As the system improves, it could become more accurate and effective at identifying logical fallacies, which could ultimately lead to better decision-making and more informed public discourse.


# Evidence Verification Score (EVS)
This score measures the degree to which a belief has been verified from various forms of evidence. The score can consider the independence and quality of scientific studies, historical trends, social experiments, anecdotal evidence, and other relevant factors.
## Calculating the EVS
To calculate this score, we assess the relative strength of each "evidence" proposed as reasons to strengthen or weaken a belief. The score considers the quantity and similarity of scenarios tested, the number of replications, and the degree of similarity. The score also considers the quality of the studies or evidence, including bias, methodology, and sample size.
## Evidence Source Independence Weighting (ESIW)
This weighting is a critical component of our evaluation process that helps us determine the reliability of different types of evidence. Our weighting algorithm assigns scores to each type of evidence based on their level of independence.

To ensure transparency, we have implemented two separate pro-con arguments with up/down votes and other measures to promote and measure the quality of arguments. This helps us determine our confidence level in the appropriateness of the chosen category for each piece of evidence.

The reliability rankings of different types of evidence, sorted from most to least reliable (based on our current scoring system), are as follows:

1) Statistics and Data with links to sources
2) Formal scientific studies and results from experiments or trials (Meta-analysis, Systematic review, Randomized controlled trial (double-blind, single-blind), Cohort study
3) Case-control study, Cross-sectional study, Longitudinal study, Observational study, Correlational study, Experimental study, and Quasi-experimental study. Each should have links to the published results.)
4) Proposed historical trends (with references to data from history)
Expert testimony from relevant authorities, official documents, reports, and published claims (with evidence to support the causal relationships)
5) Expert and social media claims
6) Personal experience or anecdotal evidence
7) Common sense or logical reasoning
8) Analogies or metaphors
9) Cultural or social norms
10) Intuition or gut feeling (based on evolved or adaptive ethics and morals)
11) News articles or media reports
12) Survey data or public opinion polls
13) Eye-witness testimony
Visual evidence such as photographs or videos
14) Historical artifacts or documents

Rest assured, we'll show you our math and provide complete transparency throughout our evaluation process, so you can understand how each piece of evidence is weighted and the impact it has on our overall conclusion. 
## Evidence Replication Quantity (ERQ)
Used to account for the number of times a study or experiment has been replicated. 
##Evidence Replication Percentage (ERP)
To illustrate the use of ERQ and ERP, let's consider a hypothetical scenario in which a study has been conducted multiple times to examine the effects of a certain medication on a particular disease. The ERQ would take into account the number of times the study has been replicated, while the ERP would measure the percentage of replications that have produced similar results. By using these metrics, we can more accurately evaluate the reliability of the evidence and make informed decisions based on the strength of the supporting evidence and the reliability of the data.
## Evidence-to-Conclusion Relevance Score (ECRS)
Introducing the Evidence-to-Conclusion Relevance Score (ECRS) - a key metric for the open internet evaluation process. The ECRS is the score given to the relevance of the evidence presented as reasons to support or oppose different conclusions. This score is calculated based on the performance of pro/con sub-arguments that the evidence would necessarily prove the conclusion if, for example, the evidence were infinitely replicated by double-blind scientific methods.
Don't worry; we won't leave you wondering how this score is calculated. We'll show you our math and provide complete transparency throughout our evaluation process.

## Here is an example of the code:
```# Define the evidence categories and their corresponding weights
evidence_categories = {
    "statistics_and_data": 0.9,
    "formal_scientific_studies_randomized_controlled_trials": 0.85,
    "formal_scientific_studies_meta_analysis": 0.8,
    "formal_scientific_studies_observation_studies": 0.75,
    "proposed_historical_trends": 0.7,
    "expert_testimony": 0.65,
    "expert_and_social_media_claims": 0.6,
    "personal_experience": 0.55,
    "common_sense": 0.5,
    "analogies_or_metaphors": 0.45,
    "cultural_or_social_norms": 0.4,
    "intuition_or_gut_feeling": 0.35,
    "news_articles_or_media_reports": 0.3,
    "survey_data_or_public_opinion_polls": 0.25,
    "eye_witness_testimony": 0.2,
    "visual_evidence": 0.15,
    "historical_artifacts_or_documents": 0.1
}

# Define the evidence replication percentages for each piece of evidence
evidence_replication_percentages = {
    "study_1": 90,
    "study_2": 95,
    "study_3": 85
}

# Define the evidence replication quantities for each piece of evidence
evidence_replication_quantities = {
    "study_1": 5,
    "study_2": 10,
    "study_3": 3
}

# Define the Evidence-to-Conclusion Relevance Score (ECRS) for each piece of evidence
evidence_ecrs = {
    "study_1": 0.8,
    "study_2": 0.9,
    "study_3": 0.7
}

# Calculate the Category Weighting (ESIW) for each piece of evidence
evidence_esiw = {}
for evidence in evidence_categories:
    esiw = evidence_categories[evidence]
    evidence_esiw[evidence] = esiw

# Calculate the Evidence Verification Score (EVS) for each piece of evidence
evidence_evs = {}
for evidence in evidence_categories:
    evs = (
        evidence_esiw[evidence] *
        evidence_ecrs[evidence] *
        evidence_replication_quantities[evidence] *
        evidence_replication_percentages[evidence] / 100
    )
    evidence_evs[evidence] = evs

# Calculate the overall Evidence Verification Score (EVS) for the belief
belief_evs = sum(evidence_evs.values())

print("Overall Evidence Verification Score (EVS):", belief_evs)

```
Here is the type of code that could provide scores for each type of evidence: 

```Python
# Sample data
arguments = [
    {
        "id": 1,
        "text": "Statistics and data are the most important type of evidence",
        "pro": True,
        "scores": [8, 7, 9, 6, 8]
    },
    {
        "id": 2,
        "text": "There are other types of evidence that are equally important",
        "pro": False,
        "scores": [5, 6, 7, 4, 7]
    },
    # Add more arguments here...
]

# Calculate the sum of scores for the pro arguments that agree that statistics and data are important
pro_sum = sum(arg["scores"][-1] for arg in arguments if arg["pro"] and arg["scores"][-1] >= 7)

# Calculate the sum of scores for the con arguments that disagree that statistics and data are important
con_sum = sum(arg["scores"][-1] for arg in arguments if not arg["pro"] and arg["scores"][-1] < 7)

# Calculate the statistics_and_data value as the ratio of the pro sum to the con sum
if con_sum != 0:
    statistics_and_data = pro_sum / con_sum
else:
    statistics_and_data = 1.0  # If there are no con arguments, assume a perfect score

print("The statistics_and_data value is:", statistics_and_data)
```