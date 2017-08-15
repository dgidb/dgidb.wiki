# Accessing the advanced search

The advanced search feature can be accessed via clicking on the "Advanced Interaction Search" text found at the bottom of the "Search Interactions" tab's search box.  From there, the default search box will be replaced with a new one where you can write your advanced search query and the presets will be expanded.  Additionally, the "Advanced Interaction Search" text will also be replaced with the text "Default interaction Search," which can be clicked on to go back to the regular search.

# How to perform an advanced search

The purpose of this feature is to allow users to make more elaborate queries into the database.  To make these more specified queries, users can use the operators "and", "or", and "not" alongside their drugs and/or genes in double quotes to focus their search's results. Capitalization is irrelevant and you can specify term type by putting [gene] or [drug] at the end of the term, though it is not required.

In addition to allowing users to search via more specified queries, this feature also acts as an 'omni-search', in that it allows users to find interactions while searching with both drug and gene search terms at the same time.

Examples of this could be:

    "FLT2" Or "Flt1[gene]"

    "FLt1" AnD "flt3" 

    "Sorafenib[drug]" noT "SUNItiniB"

In this example, the search "FLT1" or "Flt2" would return all interactions that FLT1 or FLT2 has; it is the same thing as what would be returned in the default search for these terms. For the Search "FLt1" and "flt3" it would return what the two genes have in common: in this case, only the drugs that both FLT1 and FLT3 interact with will be returned.  In the search "Sorafenib[drug]" noT "SUNItiniB" only the genes that interact with SORAFENIB but do not interact with SUNITINIB will be returned.

Parentheses can also be used to modify the user's search query.  The effect it has on the search is the same as what normally occurs in operations: it makes whatever is in the parentheses get evaluated first.

For example, the search "FLT1" and ("FLT2" or "FLT3") would evaluate "FLT2" or "FLT3" first, despite the 'or' operator being of lower precedence.

# How the operators work

The precedence of the operators go (from highest to lowest): Not, And, Or.

1. As mentioned above, the 'or' operator works the same way the default search would: it returns all interactions of either term being compared by the operator.
2. The 'and' operator acts slightly differently in different cases.  If two genes are being compared, the search will output only the drugs that both genes interact with.  If two drugs are being compared, it will output only the genes that the two drugs both interact with.  If a gene and a drug are being compared, it will only output the single interaction that both share–the interaction between the two, or none if they don't interact with one another.
3. The 'not' operator functions in that it will output all of the results from the first term except for any that the second term also interacts with; so if both the first and second term are genes, it will only output the drugs that interact with the first gene, but not the second.  If both are drugs, it will only output the genes the first interacts with, but the second does not.  If the first term is a gene and the second is a drug, the result will include all the drugs that the gene interacts with, except the drug specified as the second term.  The reverse of this is true as well.