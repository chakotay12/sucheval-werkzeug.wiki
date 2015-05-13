# Search Evaluation Toolkit

## Objectives
* Make it possible for search engine users to present their expectations
of a search engine
* ... in a way that developers can leverage to refine the search tools
* ... developed in a way that is "generic enough" so that it can be
employed with a new search tool with little development effort
* Apply this to the teachers usage of OERs search, with an enriched
interview and quantitative survey, so that criteria for adoptability,
adaptability, and relevance, are elicited.

## Components
The below components are listed as a proposed architecture to achieve
the above goals.
* The search tool, typically owned by an external party. Allows, through
the web interface, queries to be formulated and search results to be
listed, sometimes also viewed.
* The resources' web servers which may be or not the same as the search
tool's.
* The test-suites container, a web-server that contains information
about each tester user and about each test suites.
* The injectors, which adjust some of the web-page delivered by the
servers above, so as to collect user-input reporting the test results
and so as to adjust search paramters.
Example components set:
* search tool: platform.opendiscoveryspace.eu/search/
* resources' web-server: platform.opendiscoveryspace.eu
* test-suite container: our own hosted wiki
* injectors: one bookmarklet: one to operate on resources and search
tool's pages; this bookmarklet fetches scripts from the
test-suite-container, including test-suite-data

## Typical Workflow
The below is a proposed scenario that should work with the toolkit. This
scenario describes a _full testsuite evaluation_.
* The user knows platform X which has a search tool. He has a user on
the test-suite-container. He starts a new test-suite.
* The user visits the resources and adds individual resources to the
test-suite
* The user then goes to the search tool, invokes the the injector, and
launches the search with a given query.
* The user then evaluates the search result pages, by ticking checkboxes
that describe if results should be included or not, and which documents
are missing from the results. The submitted evaluation, the results
in-/out-evaluation, and the query and the context, is reported to the
test-suite container which adds an entry noting the query and the
relevant and missing documents.
* Having done several queries, the user comes back to the test-suite
page whose rendering shows a table with a link to each query and a
display of the evaluated results, as a big table. He can make this
web-page public and thus show to fellows or developers what his
expectations are and how they were fulfilled.
Many variants of this scenario are thinkable. In paticular, the _full
testsuite_ aspect is certainly avoidable and, in this case, the
evaluation would be done only for the first page of results.