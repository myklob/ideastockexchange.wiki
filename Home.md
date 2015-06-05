Welcome to the ideastockexchange wiki!

I don't know how to use GitHub yet. I have this website devoted to the project: https://sites.google.com/site/yeahneh/

I am trying to build this in Excel, Access, and later on the internet. I have Microsoft Access and Excel versions, I want to upload. 

This is the link to the Access Version:  https://drive.google.com/file/d/0B1YFAV_d4jtJVk1nNnZ1Z09LNTQ/view?usp=sharing

With the beliefs in a table called "index". That has the following fields: ID, Conclusion, and numbers for "Conclusions" that agree or disagree in the following fields: A1, A2, A3, A4, A5, A6, and D1, D2, D3, D4, D5, D6...

If you didn't the above, the A# and D# fields are the ID numbers of sub arguments that either Agree or disagree with the current argument. 

The following SQL gives you the total number of reasons to agree or disagree with each conclusion.

SELECT Index.ID, Index.Conclusion, Index.A1, A1.Conclusion AS [Reason to Agree1], Index.A2, A2.Conclusion AS [Reason to Agree2], Index.A3, A3.Conclusion AS [Reason to Agree3], Index.A4, A4.Conclusion AS [Reason to Agree4], Index.A5, A5.Conclusion AS [Reason to Agree5], Index.A6, A6.Conclusion AS [Reason to Agree6], Index.D1, D1.Conclusion AS [Reason to Disagree1], Index.D2, D2.Conclusion AS [Reason to Disagree2], Index.D3, D3.Conclusion AS [Reason to Disagree3], Index.D4, D4.Conclusion AS [Reason to Disagree4], Index.D5, D5.Conclusion AS [Reason to Disagree5], Index.D6, D6.Conclusion AS [Reason to Disagree6], IIf([Reason to Agree1] Is Not Null,1,0)+IIf([Reason to Agree2] Is Not Null,1,0)+IIf([Reason to Agree3] Is Not Null,1,0)+IIf([Reason to Agree4] Is Not Null,1,0)+IIf([Reason to Agree5] Is Not Null,1,0)+IIf([Reason to Agree6] Is Not Null,1,0) AS [As], IIf([Reason to Disagree1] Is Not Null,1,0)+IIf([Reason to Disagree2] Is Not Null,1,0)+IIf([Reason to Disagree3] Is Not Null,1,0)+IIf([Reason to Disagree4] Is Not Null,1,0)+IIf([Reason to Disagree5] Is Not Null,1,0)+IIf([Reason to Disagree6] Is Not Null,1,0) AS Ds, [As]-[Ds] AS Score
FROM ((((((((((([Index] LEFT JOIN [Index] AS A1 ON Index.A1 = A1.ID) LEFT JOIN [Index] AS A2 ON Index.A2 = A2.ID) LEFT JOIN [Index] AS A3 ON Index.A3 = A3.ID) LEFT JOIN [Index] AS A4 ON Index.A4 = A4.ID) LEFT JOIN [Index] AS A5 ON Index.A5 = A5.ID) LEFT JOIN [Index] AS A6 ON Index.A6 = A6.ID) LEFT JOIN [Index] AS D1 ON Index.D1 = D1.ID) LEFT JOIN [Index] AS D2 ON Index.D2 = D2.ID) LEFT JOIN [Index] AS D3 ON Index.D3 = D3.ID) LEFT JOIN [Index] AS D4 ON Index.D4 = D4.ID) LEFT JOIN [Index] AS D5 ON Index.D5 = D5.ID) LEFT JOIN [Index] AS D6 ON Index.D6 = D6.ID;
