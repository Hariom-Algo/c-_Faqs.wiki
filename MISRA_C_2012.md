A distinction has been drawn between rules and directives; MISRA C:2012 contains 143 rules and 16 directives. Rules are requirements that are precisely defined and can be enforced solely by analysis of the source code. Directives may not be precisely defined and compliance may require reference to design documentation, functional requirements or some degree of subjective judgement or interpretation. Examples of directives include:
“Sections of code should not be commented out”
Assembly language shall be encapsulated and isolated”
“Precautions shall be taken in order to prevent the contents of a header file being included more than once.”
 
Rules are classified as “ single translation unit ” or “ system” rules – reflecting the scope of the analysis which will be necessary in order to claim compliance. Compliance with some rules can be determined from analysis of a single translation unit – often from a small section of code. Other rules may require a much more extensive analysis of the entire code base.
It is now explicitly recognized that compliance with some rules can never be guaranteed, however well defined the rule may be and however sophisticated the available tool support. This property of a coding rule is known as “ decidability”. A decidable rule is one where, in theory, an analysis tool can always decide unequivocally whether the rule


http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.457.7274&rep=rep1&type=pdf