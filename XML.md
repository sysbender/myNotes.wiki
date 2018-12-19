
# XPATH
* location steps - path expression
* context node - path evaluation starts
* axis - relation between context and selected nodes
* predicates - further refinements

```
/ - root
/rootTag - 
//tagName
text() - text of current node
@name - "name" attribute
.. - parent
```

# XSLT
extensible stylesheet language Transformations

* applies templates to xml data
* templates are matched to XML tags in the source data
```
<xml:stylesheet> - root tag
<xsl:template match="xpath expression"> - match source tag
<xsl:template name="function"> - call function
<xsl:value-of select="xpath"> - extrac data
<xsl:attribute> - add to output
<xsl:text>  - add to output
<xsl:for-each select="xpath"> - control
<xsl:if test="condition">
<xsl:choose>
<xsl:when>
<xsl:otherwise>
<xsl:sort select="">

```


# DTD

# Schema


