# Options Token Generator screen #

This screen allows you to configure the [Token Generator][].

## Configuration option explanation ##

<table> 
 <tbody>
  <tr> 
   <th colspan="4">Configuration Options</th> 
  </tr> 
  <tr> 
   <th>Field</th> 
   <th>Details</th> 
   <th>Default</th> 
   <th>Config File</th> 
  </tr> 
  <tr> 
   <td>Number of Threads</td> 
   <td>The number of threads used during the token generation. </td> 
   <td align="center">5</td> 
   <td>Key: <code>tokengen.threadsPerScan</code><br>Value: a non-negative integer.</td> 
  </tr> 
  <tr> 
   <td>Request Delay (in milliseconds)</td> 
   <td> The time to wait before sending each request, to avoid overloading the target server. <p> <strong>Note:</strong> Given the high number of requests sent during the Token Generation increasing the delay might have a high impact on the time that the generation will take to complete. </p></td> 
   <td align="center">0</td> 
   <td>Key: <code>tokengen.requestDelayInMs</code><br>Value: a non-negative integer.</td> 
  </tr> 
 </tbody>
</table>


[Token Generator]: HelpAddonsTokengenTokengen