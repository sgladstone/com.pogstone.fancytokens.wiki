## Overview
For the "formal" tokens: 
* "Formal: Mr. and Mrs. Kline"  {greetings.joint_formal} in a CiviCRM message template
* "Formal with first name: Mr. and Mrs. Michael Kline"   {greetings.joint_formal_firstname} in a CiviCRM message template 

There is a fair amount of nuance  to what the result will look like. This is because there is a fair amount of nuance in real life etiquette, as described at http://emilypost.com/advice/guide-to-addressing-correspondence/


**Data Requirements:** 
  * The "spouse of" relationship between 2 contacts is active/enabled and neither contact is marked as deceased. 
  * One contact in the 'spouse of' relationship has gender filled in as "Female"
  * The other contact in the 'spouse of' relationship has gender filled in as "Male" 
  * Each contact in the "spouse of" relationship has an identical last name
  * The female contact has no "individual prefix" filled in, or is filled in as "Mrs."


## greetings.joint_formal_firstname

The result of the token "Formal with first name" depends on your CiviCRM data.  Some examples:

**Result:** Mr. and Mrs. Michael Kline



If the "spouse of" relationship between 2 contacts is active/enabled and neither contact is marked as deceased, YET the above data requirements are not met, then the token result will be one of the following examples:

 * Mr. Michael Kline and Ms. Judith Smith   (no one has a title, different last names)
 * Ms. Judith Smith and Mr. Michael Kline (no one has a title, different last names)
 * Mr. Michael Kline and Ms. Judith Smith-Klein (no one has a title, different last names)
 * Ms. Judith Smith-Klein and Mr. Michael Kline (no one has a title, different last names)
 * Mr. Michael Kline and Mr. Jeff Smith (no one has a title, different last names)
 * Mr. Jeff Smith and Mr. Michael Kline (no one has a title, different last names)
 * Mrs. Judith Smith and Mrs. Hannah Smith (both have a title of "Mrs.", same last name)
 * Dr. Judith Smith and Mr. Micheal Smith (One person has a title, same last name)
 * Dr. Judith Smith and Mr. Micheal Kline (One person has a title, different last names)
 * Dr. Judith Smith and Dr. Micheal Smith (Both people have a title, same last name)
 * Dr. Micheal Smith and Dr. Judith Smith (Both people have a title, same last name)
 
## greetings.joint_formal


