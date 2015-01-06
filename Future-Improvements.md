<html>
<body style="font-family:Arial,Helvetica">

 <h1><a name="Future_Improvements_and_Enhandements"></a>Future Improvements and Enhandements<a href="#Future_Improvements_and_Enhandements" class="section_anchor"></a></h1><p><ul><li><a href="#Future_Improvements_and_Enhandements">Future Improvements and Enhandements</a></li><ul><li><a href="#Transactions">Transactions</a></li><li><a href="#Client/Server_Architecture">Client/Server Architecture</a></li><li><a href="#Callbacks">Callbacks</a></li><li><a href="#Export/Import">Export/Import</a></li><li><a href="#The_GUI_library">The GUI library</a></li><li><a href="#The_User-friendly_browser">The User-friendly browser</a></li><li><a href="#Porting_to_Linux/Unix">Porting to Linux/Unix</a></li></ul></ul> <hr/></p><h2><a name="Transactions"></a>Transactions<a href="#Transactions" class="section_anchor"></a></h2><blockquote>In current version of the database engine there is no support of professional transactions. Also ones who browse source code can functions <tt>TStorage::beginTrans</tt>, <tt>TStorage::endTrans</tt> and related. They appear to the naked eye, to do with transactions. But in fact <i>&quot;transactions&quot;</i> in this sense are writing operations, that cannot interfere with the flushing mechanism.  
</blockquote><blockquote>The recommended way to implement transactions is to: 
</blockquote><ul><li>Implement a <i>transaction buffer</i> that stores uncommited pages. They would be stored as mappings: </li><pre class="prettyprint">{databaseId,segmentId,pageId} -&gt; data</pre></ul><blockquote>The transaction buffer data could be based on a segment in a <a href="Server-Architecture#Storage_Subsystem">temporary storage</a>. 
</blockquote><ul><li>Add unit tests for the transaction buffer </li><li>The transaction state would be local to thread </li><li>Modify class <tt>TAdvancedSegment</tt>, try to get non-edit-mode page from <i>transaction buffer</i> first, later from the source segment itself. </li><li>When a new segment is created within transaction, add support of uncommited segments; the unique number of each new section should be guaranted. </li><li>Copy data from transaction buffer to storage while commiting or clear transaction data while rolling back </li></ul><hr/><h2><a name="Client/Server_Architecture"></a>Client/Server Architecture<a href="#Client/Server_Architecture" class="section_anchor"></a></h2><blockquote>Now there communication between database engine and its clients is held  only by shared memory. It would be useful to enhance its feature, add support of for example of named pipes. The address of server could be stored in an environment variable 
<pre class="prettyprint">   TREE_BASE_SERVER=\\192.168.1.201</pre></blockquote><hr/><h2><a name="Callbacks"></a>Callbacks<a href="#Callbacks" class="section_anchor"></a></h2><blockquote>In some situations (for example <a href="#Export_Import">export/import</a>) the callback mechanism could be useful. To cut a long story short the <i>TreeBase</i> engine could call a client&#x27;s function. It would look like this: 
</blockquote><p>TreeBaseSvr: </p><pre class="prettyprint">   void TClientTask::Callback(TCallParams &amp;a_inParams, TCallParams &amp;a_outParams);</pre><p>TreeBase: </p><pre class="prettyprint">BOOL TTaskInfo::CallServer(TCallParams &amp;a_inParams, TCallParams &amp;a_outParams)
{
    LPCSTR pszText = NULL;

    if (m_bPipeClose)
        return FALSE;

    try{
        while(true)
        {
           a_inParams.Write(m_pPipe);
           m_pPipe-&gt;Commit();
           a_outParams.Read(m_pPipe);

           if(a_outParams.IsReturn())
               break;
           
           a_inParams.Reset();
           HandleCallback(a_outParams, a_inParams);
           a_outParams.Reset();
        }
    }
    catch (TPipeException*)
    {
        m_bPipeClose = TRUE;
</pre><hr/><h2><a name="Export/Import"></a>Export/Import<a href="#Export/Import" class="section_anchor"></a></h2><blockquote>This feature is already implemented, but it is untested and has many drawbacks. The new mechanism would be implemented inside TreeBase engine; sections could be read page by page and the callback funtions could be called using the mechanism of <a href="#Callbacks">callbacks</a> 
</blockquote><hr/><h2><a name="The_GUI_library"></a>The GUI library<a href="#The_GUI_library" class="section_anchor"></a></h2><blockquote>It would contain functions that can for example choose a section, edit security etc. 
</blockquote><h4><a name="Example"></a>Example<a href="#Example" class="section_anchor"></a></h4><p><pre class="prettyprint lang-C++"> BOOL TBASE_EditSectionSecurity(HTBSECTION a_hSection);
 </pre> <hr/></p><h2><a name="The_User-friendly_browser"></a>The User-friendly browser<a href="#The_User-friendly_browser" class="section_anchor"></a></h2><blockquote>It would be Windows-Explorer like browser of the database. It could be developed together with <a href="#The_GUI_library">GUI library</a>. But it is recommended to be portable to &quot;Linux/Unix&quot;. 
</blockquote><hr/><h2><a name="Porting_to_Linux/Unix"></a>Porting to Linux/Unix<a href="#Porting_to_Linux/Unix" class="section_anchor"></a></h2><blockquote>The current implementation works only on Windows. 
</blockquote>

</body>
</html>