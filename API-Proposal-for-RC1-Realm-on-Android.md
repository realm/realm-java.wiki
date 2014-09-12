For Realm's first release, these goals seem apparent:
<br>Widespread adoption supported by...
* Reliability of a well-funded and heavily tested product
* Usability
* Multiplatform solution
* Performance
* Leadership in data storage evolution (current best practices/trends)

The above goals imply the following practical elements for a first release of a product:
* Relative parity between iOS and Android
* Ease of use through simplicity and intuitive APIs
* Smaller tested is better than larger unreliable (MVP with emphasis on the V)

Below is a side by side comparison of existing interface or functionality with a proposal for change...

<h3>API proposed changes</h3>
<table>
<td><h5>Existing</h5></td>
<td><h5>Proposed</h5></td>
<tr><td colspan=2><h5>Section: annotations</h5></td></tr>
<tr>
<td>@Ignore</td>
<td>@Ignore (keep it)</td>
</tr>
<tr>
<td>@RealmClass (implies some kind of Class type)</td>
<td>@RealmModel (for these annotations I would somewhat parity Jackson or GSON JSON annotations)</td>
</tr>
<tr><td colspan=2><h5>Section: exceptions</h5></td></tr>
<tr>
<td colspan=2>(see section below)</td>
</tr>
<tr>
<td>IllegalMixedTypeException</td>
<td>IllegalMixedTypeException (not my favorite name but its difficult to make descriptive exception lists)</td>
</tr>
<tr>
<td>IOException</td>
<td>This may need to be changed if possible because it is too much like standard java lib</td>
</tr>
<tr>
<td>OutOfMemoryError</td>
<td>OutOfMemoryError (this should probably be a parent class of a variety of types)</td>
</tr>
<tr><td colspan=2><h5>Section: internals</h5></td></tr>
<tr>
<td>Realm (see javadoc)
</td>
<td>Realm methods: 
    <ol>
    <li> add()
    <li> remove()
    <li> find (only if we can’t add query support to RealmObject to parity iOS)
    <li> contains()
    </ol>
    <br>General:
    <ol>
    <li> I would not make the user pick the file for their Realms, but would create Realms dynamically based on class name or other descriptors.
    <li> Separate any query related language from Realm concept.
    <li> Keep the transaction methods in Realm class for iOS parity
    </ol>
</td>
</tr>
<td> RealmTableOrViewList (see javadoc)
</td>
<td> RealmList
<br> This RealmList should service the TableOrView functionality _but also serve_ as the RLMArray analog to iOS.
</tr>
<tr>
<td>
RealmArrayList
<br>RealmList
<br>RealmLinkList
</td>
<td>
These should be eliminated in favor of the RealmList above.
</td>
</tr>
<tr>
<td>
RealmProxy
<br>RealmGetter
</td>
<td>
These methods should be in a non-publicized package and hidden from the user.  I'd probably rename RealmGetter even so.
</td>
</tr>
<tr>
<td>
RealmEventHandler
</td>
<td>
This handler concerns me.  I'm not entirely certain that for a first release we should concern ourselves so much with the transaction notifications that it seems to be suggesting.
</td>
</tr>
<tr>
<td>RealmQuery
</td>
<td>So, two possible options:
   <ol>
     <li>Preferred:  Eliminate RealmQuery in favor Typing suggestion below.
     <li>Acceptable:  If we must keep RealmQuery, I suggest we limit to these methods for a first release:  <ol>
               <li>where()
               <li>sortby()
          </ol>
   </ol>
</td>
</tr>
<tr>
<td>RealmMigration
</td>
<td>Eliminate/Reduce:  This may sound rediculous, but I don't think this should be an RC1 priority.
</td>
</tr>
</table>

<h3>Annotations + Inheritence</h3>
Having to Annotate a class (RealmClass) and also inherit from RealmObject is too much work.
Can we do one or the other and get the same outcome?  Or if we need both can we make
the annotations only for the properties of the object?

If RealmObject remains, a huge RC1 goal should be that the user shouldn’t have to think in terms of whether their RealmObjects are inside/outside Realm.  The point of the Realm is to make interaction with the database seamless.  This needs to be reality, otherwise; there is no value to the Realm paradigm.

<h3>Exceptions</h3>
The exception interface is a key way of communicating back to the user and should be heavily documented when public documentation on Android Realm is provided.  Note though that java Exception handling is a pain to use especially when there are concurrency challenges.

<h3>Queries</h3>
For a first release I would simplify RealmQuery to just where() and sortby() or even better, get rid of it altogether.

Also, on iOS you’re using the RealmObject for your queries.  So, for now I would try to parity
that...make any nesting and querying based on the RealmObject even if less performant in phase 1.

The long list of functions like equalTo, between, is hugely unappealing.  

Without understanding it fully, I heard there is Typing technology you have developed that maybe should go back in the build to allow a more fluent interface for comparisons and queries.  The only hesitancy mentioned about this interface was hiding code from the user.  Which I don't think most people would mind too much as long as everything is reliable.  You could also take a variety of steps to be transparent in ways that would appease the developer's that care.

The fact that parity would be lost here to me would be worth it so that we wouldn't have to build an analogous NSPredicate in Java and we could offer easy to use functionality for building comparisons, nested queries (if supported in RC1) and other query related functionality.

---

Standard Disclaimer:  I am not really aware of the business plans for Realm.  And it is difficult to predict the industry and properly plan an API definition for Realm in the short time provided--this page is just a proposal.