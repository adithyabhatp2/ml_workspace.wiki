Train Data : 
Neg: 178122
Pos: 11607
Percent: 6.51%

Test Data :
Neg: 93576
Pos: 6186
Percent: 6.61%


## Feature Correlations with Label

### age_peak_years (Artificial)
              0         1
  Neg 0.9758629 0.8617543
  Pos 0.0241371 0.1382457

### education

   10th grade                             0.991539528 0.008460472
   11th grade                             0.989729648 0.010270352
   12th grade no diploma                  0.984461153 0.015538847
   1st 2nd 3rd or 4th grade               0.992994746 0.007005254
   5th or 6th grade                       0.993589744 0.006410256
   7th and 8th grade                      0.991057128 0.008942872
   9th grade                              0.993996998 0.006003002
   Associates degree-academic program     0.903980700 0.096019300
   Associates degree-occup /vocational    0.922230951 0.077769049
   Bachelors degree(BA AB BS)             0.802143357 0.197856643
   Children                               1.000000000 0.000000000
   Doctorate degree(PhD EdD)              0.474774775 0.525225225
   High school graduate                   0.960915944 0.039084056
   Less than 1st grade                    0.998706339 0.001293661
   Masters degree(MA MS MEng MEd MSW MBA) 0.685714286 0.314285714
   Prof school degree (MD DDS DVM LLB JD) 0.447401774 0.552598226
   Some college but no degree             0.936581857 0.063418143

### class of worker
                                          Neg         Pos
   Federal government             0.798998569 0.201001431
   Local government               0.891830761 0.108169239
   Never worked                   1.000000000 0.000000000
   Not in universe                0.991410927 0.008589073
   Private                        0.899939014 0.100060986
   Self-employed-incorporated     0.653744201 0.346255799
   Self-employed-not incorporated 0.873204247 0.126795753
   State government               0.885749386 0.114250614
   Without pay                    0.993670886 0.006329114



## Individual Feature Stats

 Label        instance.weight         age        age_peak_years  
 Neg:178122   Min.   :   37.87   Min.   : 0.00   Min.   :0.0000  
 Pos: 11607   1st Qu.: 1060.42   1st Qu.:15.00   1st Qu.:0.0000  
              Median : 1617.46   Median :33.00   Median :0.0000  
              Mean   : 1741.14   Mean   :34.09   Mean   :0.3246  
              3rd Qu.: 2193.29   3rd Qu.:49.00   3rd Qu.:1.0000  
              Max.   :18656.30   Max.   :90.00   Max.   :1.0000  
                                                                 
                        class.of.worker  detailed.industry.recode detailed.occupation.recode
  Not in universe               :94888   Min.   : 0.0             Min.   : 0.0              
  Private                       :68868   1st Qu.: 0.0             1st Qu.: 0.0              
  Self-employed-not incorporated: 8005   Median : 0.0             Median : 0.0              
  Local government              : 7516   Mean   :15.4             Mean   :11.4              
  State government              : 4070   3rd Qu.:33.0             3rd Qu.:26.0              
  Self-employed-incorporated    : 3018   Max.   :51.0             Max.   :46.0              
 (Other)                        : 3364                                                      
                       education       edu_binary      wage.per.hour    
  High school graduate      :46029   Min.   :0.00000   Min.   :   0.00  
  Children                  :45783   1st Qu.:0.00000   1st Qu.:   0.00  
  Some college but no degree:26412   Median :0.00000   Median :   0.00  
  Bachelors degree(BA AB BS):18569   Mean   :0.06043   Mean   :  56.13  
  7th and 8th grade         : 7492   3rd Qu.:0.00000   3rd Qu.:   0.00  
  10th grade                : 7210   Max.   :2.00000   Max.   :9999.00  
 (Other)                    :38234                                      
          enroll.in.edu.inst.last.wk                           marital.stat  
  College or university:  5406        Divorced                       :12144  
  High school          :  6627        Married-A F spouse present     :  631  
  Not in universe      :177696        Married-civilian spouse present:79733  
                                      Married-spouse absent          : 1368  
                                      Never married                  :83018  
                                      Separated                      : 3304  
                                      Widowed                        : 9531  
                         major.industry.code                     major.occupation.code
  Not in universe or children      :95298     Not in universe               :95298    
  Retail trade                     :16267     Adm support including clerical:14263    
  Manufacturing-durable goods      : 8683     Professional specialty        :13131    
  Education                        : 7927     Executive admin and managerial:11852    
  Manufacturing-nondurable goods   : 6602     Other service                 :11567    
  Finance insurance and real estate: 5855     Sales                         :11238    
 (Other)                           :49097    (Other)                        :32380    
                           race                          hispanic.origin        sex       
  Amer Indian Aleut or Eskimo:  2214    All other                :164313    Female:98856  
  Asian or Pacific Islander  :  5174    Mexican-American         :  8024    Male  :90873  
  Black                      : 19544    Mexican (Mexicano)       :  7211                  
  Other                      :  3338    Central or South American:  3167                  
  White                      :159459    Puerto Rican             :  3129                  
                                        Other Spanish            :  2262                  
                                       (Other)                   :  1623                  
     member.of.a.labor.union           reason.for.unemployment
  No             : 15407      Job leaver           :   567    
  Not in universe:171393      Job loser - on layoff:   928    
  Yes            :  2929      New entrant          :   410    
                              Not in universe      :183973    
                              Other job loser      :  1935    
                              Re-entrant           :  1916    
                                                              
                   full.or.part.time.employment.stat capital.gains     capital.losses   
  Children or Armed Forces          :117703          Min.   :    0.0   Min.   :   0.00  
  Full-time schedules               : 39159          1st Qu.:    0.0   1st Qu.:   0.00  
  Not in labor force                : 24978          Median :    0.0   Median :   0.00  
  PT for non-econ reasons usually FT:  3207          Mean   :  422.7   Mean   :  36.93  
  Unemployed full-time              :  2200          3rd Qu.:    0.0   3rd Qu.:   0.00  
  PT for econ reasons usually PT    :  1164          Max.   :99999.0   Max.   :4608.00  
 (Other)                            :  1318                                             
 dividends.from.stocks                       tax.filer.stat    region.of.previous.residence
 Min.   :    0.0        Head of household           : 7140    Abroad         :   441       
 1st Qu.:    0.0        Joint both 65+              : 7443    Midwest        :  3414       
 Median :    0.0        Joint both under 65         :64475    Northeast      :  2127       
 Mean   :  191.4        Joint one under 65 & one 65+: 3589    Not in universe:175400       
 3rd Qu.:    0.0        Nonfiler                    :71783    South          :  4471       
 Max.   :99999.0        Single                      :35299    West           :  3876       
                                                                                           
                        detailed.household.and.family.stat
  Householder                            :50429           
  Child <18 never marr not in subfamily  :48549           
  Spouse of householder                  :39587           
  Nonfamily householder                  :20601           
  Child 18+ never marr Not in a subfamily:11562           
  Secondary individual                   : 5804           
 (Other)                                 :13197           
           detailed.household.summary.in.household                   live.in.this.house.1.year.ago
  Householder                  :71044               No                              :14329        
  Child under 18 never married :48647               Not in universe under 1 year old:96732        
  Spouse of householder        :39600               Yes                             :78668        
  Child 18 or older            :13888                                                             
  Other relative of householder: 9161                                                             
  Nonrelative of householder   : 7226                                                             
 (Other)                       :  163                                                             
 num.persons.worked.for.employer            family.members.under.18
 Min.   :0.000                    Both parents present  : 37525    
 1st Qu.:0.000                    Father only present   :  1829    
 Median :1.000                    Mother only present   : 12408    
 Mean   :1.968                    Neither parent present:  1608    
 3rd Qu.:4.000                    Not in universe       :136359    
 Max.   :6.000                                                     
                                                                   
                                       citizenship     own.business.or.self.employed
  Foreign born- Not a citizen of U S         : 11198   Min.   :0.0000               
  Foreign born- U S citizen by naturalization:  4616   1st Qu.:0.0000               
  Native- Born abroad of American Parent(s)  :  1322   Median :0.0000               
  Native- Born in Puerto Rico or U S Outlying:  1468   Mean   :0.1774               
  Native- Born in the United States          :171125   3rd Qu.:0.0000               
                                                       Max.   :2.0000               
                                                                                    
 fill.inc.questionnaire.for.veteran.s.admin veterans.benefits weeks.worked.in.year      year     
  No             :  1506                    Min.   :0.000     Min.   : 0.00        Min.   :94.0  
  Not in universe:187850                    1st Qu.:1.000     1st Qu.: 0.00        1st Qu.:94.0  
  Yes            :   373                    Median :2.000     Median : 8.00        Median :95.0  
                                            Mean   :1.508     Mean   :23.29        Mean   :94.5  
                                            3rd Qu.:2.000     3rd Qu.:52.00        3rd Qu.:95.0  
                                            Max.   :2.000     Max.   :52.00        Max.   :95.0  
                                                                                                 
   state.of.previous.residence        country.of.birth.father   country.of.birth.mother
  Not in universe:175400        United-States     :156915      United-States:157783    
  California     :  1598        Mexico            :  9951      Mexico       :  9709    
  Utah           :  1040        Puerto-Rico       :  2629      Puerto-Rico  :  2413    
  Florida        :   801        Italy             :  2151      Italy        :  1798    
  North Carolina :   744        Canada            :  1357      Canada       :  1395    
  Oklahoma       :   596        Dominican-Republic:  1280      Germany      :  1294    
 (Other)         :  9550       (Other)            : 15446     (Other)       : 15337    
    country.of.birth.self
  United-States:171123   
  Mexico       :  5720   
  Puerto-Rico  :  1370   
  Philippines  :   828   
  Germany      :   800   
  Cuba         :   751   
 (Other)       :  9137