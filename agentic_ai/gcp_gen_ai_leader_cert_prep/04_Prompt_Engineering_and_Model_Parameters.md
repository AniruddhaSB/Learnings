# Chapter 4: Prompt Engineering & Model Parameters

*Source: Google Cloud Certified Generative AI Leader Notes (Pages 31–41)*

---

## Page 31

Prompting:  1 Zero  /  One  /  Few  Shot  Prompting:  1 Role  based  Prompting:  2 Persona-Task-Context  (PTC)  /  Role  based  Prompting:  3 Prompt  Chaining:  4 Chain  of  Thought  Prompting:  6 ReAct  (Reasoning-Action)  Prompting:  7 Prompting  in  a  Gist:  8 Experimenting  With  Model  Parameters:  8 Model  Parameter  -  Temperature:  9 Model  Parameter  -  Top  P:  9 Model  Parameter  -  Token  Limit:  10 Temperature  &  Top  P  Scenarios:  11
Prompting:

Zero  /  One  /  Few  Shot  Prompting:   Prompting  by  examples.  Zero  =>  No  example,   One  =>  One  Example,  Few  =>  2+  Examples  Zero  =>  less  accurate,   One  =>  May  go  wrong,   Few  =>  High  chance  of  correctness

## Page 32

Role  based  Prompting:

## Page 33

Persona-Task-Context  (PTC)  /  Role  based  Prompting:  Another  example  -   As  a  code  reviewer  can  you  review  my  code  to  detect  security  vulnerabilities.  Based  on  OWASP
recommendations

suggest

the

fix

too.

## Page 34

P  =>  Persona  =>  Code  Reviewer  T  =>  Task  =>  Review  code  from  security  /  vulnerability  violations  C  =>  Contex,  I  am  keen  to  know  and  fix  OWASP  vulnerabilities.

Prompt  Chaining:

## Page 35

Example  -

## Page 36

Chain  of  Thought  Prompting:

## Page 37

ReAct  (Reasoning-Action)  Prompting:

## Page 38

Prompting  in  a  Gist:

Experimenting  With  Model  Parameters:  -  Model  hyperparameters  to  control  /  influence  /  shape  the  output.  -  MOst  common  once  available  to  be  controlled  from  AI  Studio  Settings  -   -  Temperature:  -  Top  P  value  -  Number  of  Tokens.

## Page 39

Model  Parameter  -  Temperature:
Min  value:  0  Max  value:  2
For  Code  generation  -  Low  Temperature  makes  sense.  For  Creative  story  writing  -  High  Temperature  makes  sense.
Model  Parameter  -  Top  P:  -  Cumulative  sum  of  Probability  check.  -  LLM  predict  next  word  with  some  probability.  -  All  the  words  with  total  probability  <=  P  will  be  considered  as  output.  -  Initial  sentence  input  =>  “The  Cat  sat  on  the  ___”.  -  ___  =>  Next  token  to  be  predicted  by  LLM.  -  LLM  comes  with  possible  predicted  words  with  probability  for  each  -  Mat  (0.4),  sofa(0.15),  roof(0.1).  -  If  we  set  P  value  =  0.6   -  Then  Mat  (0.4)  +  sofa  (0.15)  =0.55  <  P  value  0.6  -  So  both  tokens  will  be  selected.  I.e.  -  more  uncertainty,  less  predictability.  -  If  we  set  P  value  =  0.5  -  Then  only  first  word  Mat  (0.4)  makes  it   -  As  (0.4  +  0.15  =  0.55  >  P  =  0.5)  so  sofa  is  not  selected.    -  Min  value  of  P  =  0  -  Max  value  of  P  =  1

## Page 40

-  Lower  P  =>  Less  words  allowed  to  be  chosen  =>  More  certainty  -  HIgher  P  =>  MOre  words  allowed  to  be  selected  =>  Less  certainty,  more  creativity.

Model  Parameter  -  Token  Limit:

## Page 41

Temperature  &  Top  P  Scenarios:
