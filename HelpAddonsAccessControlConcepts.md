# Access Control Testing #

This add-on enables users to compare which parts of a web-application are available to some users, do access control testing and identify potential access control issues. It allows configuration of access rules and conducts a full attack aimed to help identify sections of a web application which are accessible by unauthorized clients.

There are two main concepts related to this add-on that should be explained: the **Access Rules** and the **testing procedure**.

### Access Rules ###

In order to identify potential access control issues, ZAP needs to know which parts of the web application are supposed to be accessed by which user. In ZAP, the name for these rules is: *Access Rules* and generally have the meaning: "*PageA should/shouldn't be accessed by UserX*".

The rules are configured for a Context and, for each User of that Context, each Site Node (web page) will be associated to one of the following values:

 *  **Allowed** \- the resource **can** be accessed by the User to which the rule refers
 *  **Denied** \- the resource **should not** be accessed by the User to which the rule refers
 *  **Unknown** \- there is **no information** regarding whether the resource should or shouldn't be accessible to the User to which the rule refers

In order to simplify the access rules definition process, ZAP is making use of the tree-based structure of URLs. When analyzing the rules, an inference algorithm is used to detect the matching rules for each node based on its parent in the URL if no particular rules are defined. This means that, when configuring the access rules, only 1 rule needs to be set explicitly for an entire subtree, while for the other nodes rules are inferred. More details about this can be found on the Access Control [Context options][] help page.

### Testing procedure ###

As a whole, in order to fully perform access control testing for a web application, the next steps should be followed:

 *  the tester defines set of Users and how they authenticate;
 *  the tester defines how ZAP can identify un-authorized requests (via the Authorization panel in the Session Properties);
 *  the web-application is explored either manually or via the Spider;
 *  the tester define the Access Rules for each of the Users associated to the Context, basically letting ZAP know which parts of the web application are supposed to be accessed by which users;
 *  an ‘attack’ is performed by ZAP by trying to access every URL of the web-app from the perspective of every user;
 *  in the corresponding Status Tab, the results are displayed, showing which pages were accessed successfully by which users and marking the cases where the access rules where not followed.

**Note:** Access control testing is not allowed in `Safe` mode nor `Protected` if the context is not in scope.

## See also ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td> <a href="HelpAddonsAccessControlTab" rel="nofollow">Access Control Testing Tab</a></td> 
   <td>for a description of the status tab used by the add-on</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td> <a href="HelpAddonsAccessControlContextOptions" rel="nofollow">Access Control Context options</a></td> 
   <td>to learn about the related context options</td> 
  </tr> 
 </tbody>
</table>


[Context options]: HelpAddonsAccessControlContextOptions