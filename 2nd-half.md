
### item元素   

item元素表示出版物资源

>     元素名称

>        item

>     用法

>        manifest的子元素，可重复。

>     属性

>        id[要求]

本元素的ID[（XML）]( http://idpf.org/epub/301/spec/epub-publications.html#refXML)，必须全文唯一。 

>        href [要求]  

指定本item所描述的出版物资源位置的IRI[（RFC3987）]( http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)。

>        media-type [要求]

指定本item所描述出版物资源的资源类型、格式[（RFC2046）]( http://idpf.org/epub/301/spec/epub-publications.html#refRFC2046)。

>         fallback [有条件的要求]

为非核心媒体类型定义备选的IDREF[（XML）]( http://idpf.org/epub/301/spec/epub-publications.html#refXML)。

更多信息请看[Manifest Fallbacks]( http://idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow-manifest)。

>           properties [可选]

空格隔开的[property]( http://idpf.org/epub/301/spec/epub-publications.html#sec-property-datatype)值列表。

本规范定义的一组属性请看：[Manifest item Properties]( http://idpf.org/epub/301/spec/epub-publications.html#sec-item-property-values).

>         media-overlay [可选]

IDREF（[XML]( http://idpf.org/epub/301/spec/epub-publications.html#refXML)），指定本item所描述资源的媒体叠加文件[ (Media Overlay Document)]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-media-overlay-document)。

更多信息请看（[MEdiaOverlays301]( http://www.idpf.org/epub/301/spec/epub-publications.html#refOverlays3)）之[Packaging]( http://idpf.org/epub/301/spec/epub-mediaoverlays.html#sec-docs-package)。

>         内容模式

>            空

manifest里面的每个item元素通过自己的href属性提供的IRI指定一个出版物资源。IRI可以是绝对的，也可以是相当的。对相对IRI，阅读系统在把它们变成绝对IRI时，必须用包文件的IRI作为基础。因此产生的绝对IRI在整个manifest范围内必须是唯一的。

所有的出版物资源，不论是EPUB容器所含的，还是远程的，都必须引自manifest。关于具体媒体类型资源的位置要求，请参看[Publication Resource Locations]( http://idpf.org/epub/301/spec/epub-publications.html#sec-resource-locations)。

由item元素指定的出版物资源，必须符合由media-type属性提供的MIME媒体类型推定出来的适用规范。核心媒体类型（[Core Media Type Resources]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-publication-resource-cmt)）必须使用[EPUB Core Media Types]( http://idpf.org/epub/301/spec/epub-publications.html#tbl-core-media-types)指定的媒体类型。

所有的外来资源[Foreign Resources]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-publication-resource-foreign)都必须按照[Restrictions and Fallbacks]( http://idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow)定义的提供fallback。

所有资源都必须按照[Manifest item Properties]( http://idpf.org/epub/301/spec/epub-publications.html#sec-item-property-values)里面的定义，通过item元素[properties](http://idpf.org/epub/301/spec/epub-publications.html#attrdef-item-properties)属性来声明适用的元数据。用nav属性声明正好一个item，作为出版物导航文件（[EPUB Navigation Document]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-nav)）。 

阅读系统必须忽略所有它们不认识的描述性元数据属性。

manifest不是自引用的：它不能够包含指向包文件自己的item。

>     注意
>     manifest里item的次序不重要。内容文件的表达顺序由spine提供。

例子

下例说明只含有核心媒体类型资源的manifest。

```
<manifest>
    <item id="nav" 
          href="nav.xhtml" 
          properties="nav"
          media-type="application/xhtml+xml"/>
    <item id="intro" 
          href="intro.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="c1" 
          href="chap1.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="c1-answerkey" 
          href="chap1-answerkey.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="c2" 
          href="chap2.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="c2-answerkey" 
          href="chap2-answerkey.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="c3" 
          href="chap3.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="c3-answerkey" 
          href="chap3-answerkey.xhtml" 
          media-type="application/xhtml+xml"/>    
    <item id="notes" 
          href="notes.xhtml" 
          media-type="application/xhtml+xml"/>
    <item id="cover" 
          href="./images/cover.svg" 
          properties="cover-image"
          media-type="image/svg+xml"/>
    <item id="f1" 
          href="./images/fig1.jpg" 
          media-type="image/jpeg"/>
    <item id="f2" 
          href="./images/fig2.jpg" 
          media-type="image/jpeg"/>
    <item id="css" 
          href="./style/book.css" 
          media-type="text/css"/>   
    <item id="pls" 
          href="./speech/dict.pls" 
          media-type="application/pls+xml"/>
</manifest>
```

下例说明含有两个外来资源的manifest，因此需要使用[fallback chain mechanism]( http://idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow-manifest)来提供备选内容。fallback链以核心媒体类型结束。 

```
<manifest>
    <item id="item1" 
          href="chap1_docbook.xml" 
          media-type="application/docbook+xml" 
          fallback="fall1"/>
    <item id="fall1" 
          href="chap1.xml" 
          media-type="application/z3986-auth+xml" 
          fallback="fall2" />
    <item id="fall2" 
          href="chap1.xhtml" 
          media-type="application/xhtml+xml"/> 
    … 
</manifest>
```

>         注  

properties属性的使用也可以参考[Manifest item properties]( http://idpf.org/epub/301/spec/epub-publications.html#examples-item-properties)的例子。

### spine元素  

通过定义（[manifest item references]( http://idpf.org/epub/301/spec/epub-publications.html#sec-itemref-elem)）的序列化清单，spine元素定义出版物给定Rendition内容的默认阅读顺序。

>     元素名称

>       spine  

>     用法

>       package要求的三级子元素，在manifest后面。

>     属性

>       id[要求]

本元素的ID（[XML]( http://idpf.org/epub/301/spec/epub-publications.html#refXML)），必须全文唯一。  

>       toc [可选]

IDREF（[XML]( http://idpf.org/epub/301/spec/epub-publications.html#refXML)），为manifest定义取代NCX的item。
更多信息请参看[NCX Superseded]( http://idpf.org/epub/301/spec/epub-publications.html#ncx-superseded NCX)。

>       page-progression-direction [可选]

>          出版物内容流动的全局方向。  
>          许可的值所ltr（从左到右）、rtl和default.
>          当指定值为default的时候，作者不说明优先级，阅读系统可以选择渲染方向。
>          当该属性没有确定的时候，要假定值为default。 

>       内容模式

一个或者多个[itemref]( http://idpf.org/epub/301/spec/epub-publications.html#elemdef-spine-itemref)元素[要求]

spine表示manifest所列出版物资源的有序子集，为给定的rendition提供默认的阅读顺序。  

阅读系统必须提供手段按照spine定义的顺序渲染rendition，包括：1），将spine里面的第一个主要itemref作为默认阅读顺序的开始；2），按照spine所给的顺序渲染接下来的项目。 
彼此连接？组成？spine里面的？EPUB内容文件的全部EPUB内容文件，自身必须列在spine里【All EPUB Content Documents that are linked to from EPUB Content Documents in the spine MUSTthemselves be listed in the spine.】。  

连接的文件包括引用自a元素以及area元素的href属性，也包括脚本链接（比如使用DOM事件和/或表格元素（form elements）。彼此连接？组成？spine里面的？EPUB内容文件的全部EPUB导航文件，无论导航文件是否含在spine元素里，也必须列在spine里【All EPUB Content Documents linked to from the EPUB Navigation Document MUST be listed in the spine, as well, regardless of whether the Navigation Document has been included in the spine.】。列出连接文件的要求得递归应用（即，所有的连接？组成？spine里面的？内容文件的全部也得列出，如此等等）。 

尽管page-progression-direction属性设定了出版物的全局流动方向，单个内容文件或内容文件的部分可以覆盖这个设置(如通过CSS的direction和writing-mode属性)。阅读系统也可以提供覆盖默认方向的机制(例如，允许使用可选样式表的按钮和设置）。  

阅读系统必须忽略XHTML Content Documents里pre-paginated定义的页面进行方向。page-progression-direction属性定义从一个固定页面到下一个固定页面的方向。 

### NCX被取代

[OPF2](http://idpf.org/epub/301/spec/epub-publications.html#refOPF2 )里定义的NCX为（[ContentDocs301]( http://www.idpf.org/epub/301/spec/epub-publications.html#refContentDocs3)的）EPUB的导航文件（[EPUB Navigation Documeent](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-xhtml-nav)）所取代了。为了向前兼容的目的，EPUB出版物可以包含NCX，但是EPUB3阅读系统必须忽略NCX。

>         注：
>         由于EPUB2的NCX和EPUB3的导航文件采用不同的机制确定包文件(分别是toc属性  
>         和manifest清单里item元素的nav属性)，它们可以在EPUB3出版物里不冲突地共存。

### itemref元素 

spine的itemref子元素表达出版物资源[（尤其）]( http://www.idpf.org/epub/301/spec/epub-publications.html#confreq-spine-itemtypes)是EPUB内容文件）的顺序列表。itemref元素的次序定义出版物给定rendition的默认阅读顺序。

>          元素名称

>            itemref

>          用法

>            spine的子元素，可重复。

>          属性  

>            idref [要求]

对manifest的[item](http://www.idpf.org/epub/301/spec/epub-publications.html#elemdef-package-item) 
加以标示的IDREF（[XML](http://www.idpf.org/epub/301/spec/epub-publications.html#refXML)），。
 
>            linear [可选]

>                  确定引用的内容是否是主内容。
>                  本属性的值必须是yes或no。默认值是yes。 

>            id [可选]

>                  本元素的ID，必须在整个文件范围内部唯一。

>            properties [可选]

>                  空格隔开的property值列表。  

请参看规范定义的属性组：[Spine itemref Properties](http://idpf.org/epub/301/spec/epub-publications.html#sec-itemref-property-values)。

>            内容模式

>              空

每个itemref元素必须通过它的idref属性引用manifest里的一个item。  

每个被引用的manifest的item必须是
a)EPUB内容文件，或
b) 另一个类型的出版物资源，且不论它是核心媒体类型资源还是外来资源，
都必须在其fallback链里包含一个EPUB内容文件。 

>               注
>               虽然EPUB出版物里要求有EPUB导航文件，在spine则是可选的。

itemref元素的linear属性说明spine里面所引用的项目被设置为主(yes)还是辅助(no)。每个rendition至少需要有一个主itemref。本属性可用来使阅读系统把主体内容的表达从辅助内容区分开来。例如，辅助内容可以显示在弹出窗口，或者从有声渲染里省略掉。
阅读系统应该让用户能够控制是否把非线性内容以默认的阅读顺序进行渲染。

所有可应用的描述性元数据属性，比如那些定义在[Spine itemref Properties](http://idpf.org/epub/301/spec/epub-publications.html#sec-itemref-property-values)里的，都应该通过properties属性加以声明。 

阅读系统必须忽略所有在properties属性定义的、它们不认识的元数据。 

例子

下例说明spine元素和上面的manifest例子[（manifest example above）](http://idpf.org/epub/301/spec/epub-publications.html#example-manifest-cmt)。

```
<spine page-progression-direction="ltr">
    <itemref idref="intro"/>
    <itemref idref="c1"/>
    <itemref idref="c1-answerkey" linear="no"/>
    <itemref idref="c2"/>
    <itemref idref="c2-answerkey" linear="no"/>
    <itemref idref="c3"/>
    <itemref idref="c3-answerkey" linear="no"/>
    <itemref idref="notes" linear="no"/>
</spine>
```
### guide元素 [废弃了] 

OPF2的guide元素被废弃了，代之以EPUB导航文件的landmarks特性。更多信息请参看[The landmarks nav Element](http://idpf.org/epub/301/spec/epub-contentdocs.html#sec-xhtml-nav-def-types-landmarks )。

为了向前兼容EPUB2阅读系统，作者可以在包文件里包括guide元素。如果EPUB导航文件含有landmarks特性，EPUB3阅读系统必须忽略EPUB3里面提供的guide元素。

### bindings元素 
对于本规范不支持的媒体类型，bindings元素为它们定义一组定制的操柄（a set of custom handlers)。

>     元素名称

>     bindings

>     用法

>         package的可选第四、第五子元素，在spine或guide后面。

>     属性

>         无 

>     内容模式

一个或多个[mediaType](http://idpf.org/epub/301/spec/epub-publications.html#elemdef-mediaType)元素（要求）。

package元素最多可以包含一个bindings元素。

bindings元素给作者提供包含fallbacks的手段，否则只有靠[HTML5](http://idpf.org/epub/301/spec/epub-publications.html#refHTML5)的object元素的内在fallback机制才能够实现。bindings实现的fallbacks更加复杂。有bindings元素的时候，阅读系统必须利用bindings元素来处理那些引用了不支持的媒体类型的object元素。

bindings元素的每个mediaType子元素为出版物的[XHTML Content Documents]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml)里面引用的外来媒体类型之一定义一个专有操作。 

当在处理文件的过程中遇到不支持的媒体类型的时候，阅读系统为了找到相匹配的操作，必须在bindings元素里查找handler，检查每个mediaType元素的[media-type](http://idpf.org/epub/301/spec/epub-publications.html#attrdef-mediaType-media-type)属性(在尝试进行任何fallback处理之前)。如果找到相配的，元素的[handler](http://idpf.org/epub/301/spec/epub-publications.html#attrdef-mediaType-handler)属性所指向的XHTML内容文件必须被实例化以取代所指向的资源。如果找不到相配的，阅读系统应该继续正常的fallback处理(例如，为object寻找内在的fallback）。
阅读系统必须实例化指定的操作，就仿佛它是用下面的参数从object元素的data属性引用的：

src

其值必须是指向资源的IRI（[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)）(就是object元素的data属性值)。  

type

    其值必须是资源媒体类型(就是object元素的media-type属性值)。 

元素的其它所有子param都必须类似地加为参数：把param的name属性用作新的参数名，其value属性作为新的value。 

例如，下面的object元素含有外来媒体类型：

```
<object data="horse.ogg" media-type="audio/ogg"/>
    <param name="autoplay" value="false">
</object>

```

将导致下面的查询字符串在处理后被发送给XHTML Content Document操柄：

src=horse.ogg&type=audio/ogg&autoplay=false

生成的查询字符串里面所有的IRI保留字符，包括\<，\>，”，空格，\{，\}，\|，\\，\^和\`都必须根据[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)来编码、解码。

引用交由bindings元素处理的媒体类型的object元素，只在spine引用的XHTML内容文件里对它们进行处理(也就是，在[container-constrained scripting contexts](http://idpf.org/epub/301/spec/epub-contentdocs.html#sec-scripted-content-models)里忽略它们)。

例子

下面的部分例子表明怎样利用bindings来提供一个幻灯片。

考虑具有下面包文件的EPUB出版物的Rendition：  
```
<package …>
    …
    <manifest>
        <item id="pict1" 
            href="images/Pict1.jpg" 
            media-type="image/jpeg"/>
        …
        <item id="content" 
            href="content.xhtml" 
            media-type="application/xhtml+xml"/>
        <item id="impl" 
            href="impl.xhtml" 
            media-type="application/xhtml+xml" 
            properties="scripted"/>
        <item id="slideshow" 
            href="slideshow.xml" 
            media-type="application/x-demo-slideshow"/>
    </manifest>
    
    <bindings>
        <mediaType handler="impl"
            media-type="application/x-demo-slideshow"/>
    </bindings>
    …
</package>

```

以及content.xhtml文件里面下面的内容：  

```
<html …>
    …
    <body>
        …
        <object data="slideshow.xml" 
            type="application/x-demo-slideshow">
            <img src="images/Pict1.jpg"/>
            <img src="images/Pict2.jpg"/>
            <img src="images/Pict3.jpg"/>
            <img src="images/Pict4.jpg"/>
        </object>
        …
    </body>
</html>  


以及slideshow.xml文件里面下面的内容：   

```<slides>
    <slide src="images/Pict1.jpg" dur="3"/>
    <slide src="images/Pict2.jpg" dur="3"/>
    <slide src="images/Pict3.jpg" dur="3"/>
    <slide src="images/Pict4.jpg" dur="3"/>
</slides>  

```
取决于用户的阅读系统的能力，它们将能够看见幻灯片下面的渲染之一：  

* 如果阅读系统支持本地的幻灯片格式，它将按slideshow.xml滚动渲染一组图片。  
* 如果阅读系统不支持幻灯片媒体类型，但支持脚本，它能够检查包文件里面的bindings元素，来寻找脚本化备选处理。在那里它将引用含有handler的文件(impl.xhtml)。阅读系统现在可以加载这个文件来渲染幻灯片的JavaScript化的对等物（未显示源代码）。  
* 如果阅读系统不支持幻灯片媒体类型，也不支持脚本，它将使用object元素所指定的备选图片来显示所有图片的静态组。

### mediaType元素  

mediaType元素为[Foreign Resource](http://idpf.org/epub/301/spec/epub-publications.html#gloss-publication-resource-foreign)（外来资源）媒体类型赋予一个操柄（[XHTML Content Document](http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml)）。

>     元素名称

>        mediaType

>     用法

[bindings](http://idpf.org/epub/301/spec/epub-publications.html#elemdef-bindings)的子元素，可重复。


>     属性

>        media-type [要求]

媒体类型[（RFC2046）](http://idpf.org/epub/301/spec/epub-publications.html#refRFC2046)，指定待操作资源的类型、格式。

>        handler [要求]

IDREF（[XML](http://idpf.org/epub/301/spec/epub-publications.html#refXML)），标识待调用的XHTML内容文件的manifest，以操作本元素所指定的类型的内容。 
 
>     内容模式

>        无

bindings元素的每个子mediaType必须在其media-type属性里定义一个唯一的内容类型。而且所指定的媒体类型不得为核心媒体类型。  

所要求的handler属性必须指向manifest里item的ID（[XML](http://idpf.org/epub/301/spec/epub-publications.html#refXML)），manifest是此媒体类型的默认实施。引用的item必须是XHTML内容文件。

所有指定为handler的XHTML内容文件，在[manifest](http://idpf.org/epub/301/spec/epub-publications.html#gloss-manifest)的[item](http://idpf.org/epub/301/spec/epub-publications.html#sec-item-elem)的[properties](http://idpf.org/epub/301/spec/epub-publications.html#attrdef-item-properties)属性里，都必须设置[scripted](http://idpf.org/epub/301/spec/epub-publications.html#scripted)属性。


### collection元素  

collection元素定义一组相关资源。

>     元素名称

>        collection

>     用法

Package元素的第六个子元素，可重复。

>     属性

>       xml:lang [可选]

指定使用内容的语言和运载元素以及子元素的属性值，见XML的2.12节所定义的Language Identification。

dir[可选]

     指定内容的基本文本方向和载体元素及其子元素的属性值。 
由Unicode确定的固有方向优先级高于本属性。
许可值是ltr（从左到右）和rtl（从右到左）
  id[可选]
本元素的ID（XML），必须全文唯一。  
Role[需要]  
指定collections的性质，定义见后。  

内容模式  
按照如下顺序：metadata[可选]，(collection[1或者多个]，或者(collection[0到1]，link[1或者多个]))  

Collection元素使得资源可以分成合乎逻辑的单位（group），作各样的用途：使得散布在多个EPUB内容文件上面的内容重新拼凑到一个有意义的单元（例如，散裂在多个文件里的索引）；确定用作专门目的的资源（例如预览内容）；或者是把关于特定rendition的额外信息搜集在一起。  
本节所定义的collection元素，表示一个框架类，得从其中做具体的实施（如借着IDPF的次级规范）。这样的实施必须定义collection在rendition里面的目的，还有让它能够合宜地生成并且使用的全部要求（尤其是有别于下面通用框架的一切具体要求）。  
每个实施都得定义一个role值，唯一地确定全部合规的collection元素。包文件里面每个collection元素的作用，必须得由其role属性确定，其值必须是一个或者多个NMTOKEN（[XSD-DATATYPES]( http://www.idpf.org/epub/301/spec/epub-publications.html#refXSDDatatypes)），且/或是完整的IRI（[FRC3987]( http://www.idpf.org/epub/301/spec/epub-publications.html#refRFC3987)）。NMTOKEN值的使用，保留给为IDPF所定义的role。它们都注册在http://www.idpf.org/epub/vocab/package/roles。没有在这里注册的NMTOKEN值都是非法的。本节没有对role进行定义。  
第三方也许会为collection元素定义定制的role，这些role必须使用完整的IRI加以确定。定制的role，在确定IRI的时候，在主元素里不得含有“idpf.org”字符串。  

	  注  
	为了确保定制role在阅读系统上面的交互可操作性，强烈期望实施人员把对collection的使用建档在http://www.idpf.org/epub/extensions/roles。  

Collection的可选子元素metadata是对包文件metadata元素的改编，在语法和语义方面有下列不同：  
* 默认的情形，不需要metadata；  
* 包文件级别所限制的对metadata元素，可以在这里改写；  
* 所有的主要metadata表达式，都应用于collection；  

* Refines属性不得引用所在collection之外的元素；  
* 不得包含[OPF2的meta元素]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-opf-meta-elem)。  

Collection可以通过包含一到多个子级collection元素来定义子集合。  

Collection的可选link子元素是对metadata的link元素的改编，在语法和语义方面有下列不同：  

*属性href可以引用所有的资源，包括manifest所列的；

*属性href的IRI值可以有一个碎片组件，用以指明collection只包括资源的一部分或者一小块；  

*属性rel是可选的；  

*不得包含refines属性；  

每个link必须引用一个组成员。各link元素的顺序不重要。  
对collection元素的具体实施，可以剪裁上面所定义的要求，以更好地反映它们的需要（即，要求metadata，对元素和属性的使用添加更多的限制，或者让link元素的顺序成为要素。不过，由此产生的内容模式必须是合乎本节规定的良好子集（也就是说，具体的实施不能够引入新的元素或者属性，也不得重新引入上面明确禁止的）。具体的实施，定义collection的时候不得改写manifest和spine的要求。  
依本规范，阅读系统对collection的支持是可选的。阅读系统必须忽略那些定义了不可识别的role的collection。  
对Rendition的渲染不得依赖于对collection元素的识别。内容必须对用户是完全可消费的，不得有任何的信息丢失或者是显著的恶化。  

例子  
下例显示两个XHTML内容文件的组合，生成一个单个单元。  
```
<package …>
    …
    <collection role="http://example.org/roles/unit">
        <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
            <dc:title>Foo Bar</dc:title>
        </metadata>
        <link href="EPUB/xhtml/foo-1.xhtml"/>
        <link href="EPUB/xhtml/foo-2.xhtml"/>
    </collection>
    …
</package>


```

# Package Metadata 包元数据
## 出版物识别符  
### Unique Identifier 唯一识别符 

包文件出版物的作者有责任包含一个基本标识符，它对某个具体EPUB出版物是独特且唯一的。该唯一标识符，不管是选择的还是赋值的，必须存放在包元素据的[dc:identifier](http://idpf.org/epub/301/spec/epub-publications.html#sec-opf-dcidentifier)元素里，并且在package元素的package element属性里被引用为Unique Identifier。

虽然不是静态的，应该尽量不要改动出版物的唯一识别符。在为出版物更新元素据、修理勘误表或其它小更改的时候，不要发新的标识符。

### Release Identifier 发行识别符 

EPUB出版物的唯一标识符通常不应该因为每个包或其内容的轻微修订就改变，希望唯一标识符为了引用和发行的缘故都尽量能够持久。然而，出版物每次发行一般都要求新版本可以唯一识别，这就导致了矛盾的需求，即可靠又可变的唯一标识符。

为了解决这个问题，就是不改变唯一标识符，而又识别小的修改和发布，本规范定义了发行标识符的语义，也就是对具有相同唯一识别符的各出版物加以区分和按序排列的手段。发行标识符不是包中metadata段的实际属性，而是一个可以从元数据要求的两个数据得到的值：唯一标识符和Rendition的最后修改日期。
放在一起，合并后的值代表一个唯一的身份，可以用来区分某个EPUB布置的任一特定版本。为了确保发行标识符可以构建，出版物必须包含正好一个含有最后修改日期（见[meta](http://idpf.org/epub/301/spec/epub-publications.html#elemdef-meta)）的[DCTERMS](http://idpf.org/epub/301/spec/epub-publications.html#refDCTERMS)modified属性。这个属性的值必须是一个XML Schema [XSD-DATATYPES](http://idpf.org/epub/301/spec/epub-publications.html#refXSDDatatypes)
 dateTime，符合下面的日期格式：

CCYY-MM-DDThh:mm:ssZ

修改日期必须表示为UTC（Coordinated Universal Time，世界标准时间），必须以时区符号Z结尾。

虽然不是包元数据的一部分，为了引用和其它用途，本规范要求使用@作为分隔（即“id@date”），来构建标识符的所有字符串。连接字符串时不得包含空格。

''以下示例显示唯一标识符和修改日期如何结合起来，形成“发行标识符”。''

```
<metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
    <dc:identifier id="pub-id">urn:uuid:A1B0D67E-2E81-4DF5-9E67-A64CBE366809</dc:identifier>
    <meta property="dcterms:modified">2011-01-01T12:00:00Z</meta>
    …
</metadata>   

```
results in the Package ID:

urn:uuid:A1B0D67E-2E81-4DF5-9E67-A64CBE366809@2011-01-01T12:00:00Z

请注意，有可能分隔符出现在唯一标识符里，因为这些标识符可以是任何字符串值。因此，在把发行标识符分解成组件的时候，必须在它的最后一个@处进行分开。

发行标识符不取代唯一标识符，但它代表一个手段，通过它同一出版物的不同版本可以被区分，也可以为销售渠道和阅读系统所识别。所要求的时间戳以其固有的时间顺序，无需知道此前的确切标识符，即可把出版物按照顺序排列。

因此，发行标识符允许对一套出版物进行检查，以确定它们是相同出版物的同一版本、单一出版物的不同版本，抑或相异和类似出版物的组合。   

	注
	在EPUB容器（[EPUB Container]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-container)）包含EPUB出版物的一个或多个Rendition的时候，对每个默认渲染（[Default Rendition]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-rendition-default)）更新最后修改日期——即便是没有更新——有助于保证EPUB出版物不会看起来还是上一个发行版本。原因在于阅读系统只需要处理默认渲染。
## 词汇关联机制  
### 概述 
本节为说明性文字。

property、properties、rel和scheme等属性使用属性数据类型]（[property data type](http://idpf.org/epub/301/spec/epub-publications.html#sec-property-datatype)）来代表元数据词汇里的术语。和[RDFa10](http://idpf.org/epub/301/spec/epub-publications.html#refRDFa)的CURIE相似，属性数据类型代表一个紧凑型的IRI[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)，简化从标准词汇里创作元数据。  

属性值是一个由前缀和引用组成的表达式，其中前缀——无论是字面的还是暗示的——是一个IRI的速记映射，此IRI通常落实到一个术语词汇。当前缀被转换为其IRI表达并且与引用结合的时候，所得到的IRI通常落实到该词汇内的一个片段，内含人机可读、有关该术语的信息。

为了帮助阅读系统在处理属性值，需要一个手段，把某个前缀映射的IRI建立起来，本规范定义了三个这样的机制：

* 默认的词汇表——当属性值没有前缀的时候定义映射;
* 一组保留的前缀——这些映射是预先定义的（即，所有的阅读系统都识别它们），不加声明即可使用;
* prefix属性——在根package元素上创建新前缀映射的一个声明手段。

### 默认词汇 
 
默认词汇是不需要加前缀就能够用其术语的词汇，而且其术语必须始终没有前缀。  

由于包文件之于metadata术语有多个用法，就没有定义一个单独的默认词汇。相反，定义了多个默认词汇，以供接受
[Property data type]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-property-datatype)的各属性之用。具体是:

	为meta property, meta scheme, item properties和itemrefproperties定义了[Package Metadata Vocabulary](http://idpf.org/epub/301/spec/epub-publications.html#sec-package-metadata-vocab)默认词汇。如果这些属性有任何一个的属性值不含前缀，则应该使用IRI（[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)）柄http://idpf.org/epub/vocab/package/＃ 来生成IRI。  
	为link rel属性定义了默认词汇[Package Relationship Vocabulary]( http://www.idpf.org/epub/vocab/package/link/)。如果这个属性的属性值不含前缀，则应该使用IRI（[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)）柄http://idpf.org/epub/vocab/package/link/＃ 来生成IRI。

与Package Metadata Vocabulary和Package Relationship Vocabulary相关的IRI，不得使用[prefix](http://idpf.org/epub/301/spec/epub-publications.html#sec-prefix-attr)属性给它加前缀。

### 保留前缀 

本规范专门保留了一组前缀，作者可以用在包元数据里。这些前缀定义在规范文件里[EPUB Package Document Reserved Prefixes]( http://www.idpf.org/epub/vocab/package/pfx)。  
这个文件里定义的这些前缀单独维护更新，有别于本规范，而且随时修改。  
借助于预定义的URI，阅读系统必须落实包文件里用到的所有保留前缀。在[prefix attribute](http://idpf.org/epub/301/spec/epub-publications.html#sec-prefix-attr)里不得改写保留前缀，但是阅读系统在遇到这些本地改写的时候则要使用它们。  

由于对阅读系统的保留前缀和更新所做的修改并不总是同步的，在遇到不识别（也就是说，非保留的、也没有借着prefix attrribute声明的）的前缀的时候，阅读系统不可以挂掉。  
 

### prefix属性 
prefix属性定义本规范未[保留词汇](http://idpf.org/epub/301/spec/epub-publications.html#sec-metadata-reserved-vocabs) 保留其它前缀映射。 

prefix属性的值是由空格隔开的表，有一个或多个如下格式的prefix-IRI映射：
 

(EBNF作品 [ISO/IEC 14977](http://www.iso.org/iso/iso_catalogue/catalogue_tc/catalogue_detail.htm?csnumber=26153) )。所有的终止符号都位于Unicode的“Basic Latin”区块(U+0000 to U+007F)。

[Prefixes]( http://www.idpf.org/epub/301/spec/epub-publications.html#prefix.ebnf.def) = [mapping](http://www.idpf.org/epub/301/spec/epub-publications.html#prefix.ebnf.mapping), { whitespace[](), { whitespace } , mapping } ; 
  
[mapping]( http://www.idpf.org/epub/301/spec/epub-publications.html#prefix.ebnf.mapping) = prefix , ":" , space , { space } , ? xsd:anyURI ? ;   

[prefix]( http://www.idpf.org/epub/301/spec/epub-publications.html#prefix.ebnf.prefix) = ? xsd:NCName ? ;   

[space]( http://www.idpf.org/epub/301/spec/epub-publications.html#prefix.ebnf.space) = #x20 ;   

[whitespace]( http://www.idpf.org/epub/301/spec/epub-publications.html#prefix.ebnf.whitespace) = (#x20 | #x9 | #xD | #xA) ;   


下例说明用prefix属性声明foaf（朋友的朋友）的前缀以及DBPedia(dbp)。  
```
<package … 

	prefix="foaf: http://xmlns.com/foaf/spec/

		 dbp: http://dbpedia.org/ontology/">

	…

</package>   
```

为了避免冲突，不得使用prefix属性定义映射到默认词汇（[default vocabulary]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-metadata-default-vocab)）的前缀。如果prefix含有对预定义前缀（[pre-defined prefix]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-metadata-reserved-vocabs)）的声明，阅读系统必须使用prefix attribute里定义的URI映射，不必管它是不是映射到和预定义前缀相同的URI。  

保留了'_'前缀用于将来和RDFa（[RDFa11](http://idpf.org/epub/301/spec/epub-publications.html#refRDFa)）处理兼容，因此不得被定义。

### property数据类型 

#### 句法   

property数据类型是表达IRI（[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)）的紧凑手段，含一个可选的前缀，被冒号与所引用的地址分开。


(EBNF作品 [ISO/IEC 14977](http://www.iso.org/iso/iso_catalogue/catalogue_tc/catalogue_detail.htm?csnumber=26153))。所有的终止符号都位于Unicode的“Basic Latin”区块(U+0000 to U+007F)。  

property	=	[ prefix , ":" ] , reference;  

prefix	=	? xsd:NCName ? ;  

reference	=	? irelative-ref ? ;	/* as defined in [RFC3987] */

property数据类型，衍生自CURIE数据类型，是CURIE的子集。 CURIE定义在[RDFa10](http://idpf.org/epub/301/spec/epub-publications.html#refRDFa)。

下例显示由前缀dcterms和modified引用构成的属性值。  
```
<meta property="dcterms:modified">2011-01-01T12:00:00Z</meta>  
```

[处理]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-property-processing)之后，属性应该扩展到下面的IRI:

http://purl.org/dc/terms/modified

理由就在于dcterms:prefix是[保留前缀]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-metadata-reserved-vocabs)，映射到IRI http://purl.org/dc/terms/。

当一个前缀从属性值里被省略掉，所表达的引用表示来自默认词汇[default vocabulary](http://idpf.org/epub/301/spec/epub-publications.html#sec-metadata-default-vocab)的术语。  

下例显示属性值从[default vocabulary](http://idpf.org/epub/301/spec/epub-publications.html#sec-metadata-default-vocab)得到。   
```
<meta … property="role">aut</meta>   
```

当默认词汇的IRI和引用串接起来，该属性扩展到： 

http://idpf.org/epub/vocab/package/#role
  
空字符串即使是符合上面的定义，也不代表合适的属性值。

#### 处理 
阅读系统必须使用下面的规则从某个属性来生成IRI（[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)）：

* 如果属性只由一个引用构成，IRI的获得方法是把与默认词汇（[default vocabulary](http://idpf.org/epub/301/spec/epub-publications.html#sec-metadata-default-vocab)）相关的IRI柄串接到引用。 
* 如果属性由引用和前缀构成，IRI的获得方法是把与prefix相关的IRI柄串接到引用。如果没有定义相配的prefix，这个属性将不合法。

由此产生的IRI必须符合[RFC3987](http://idpf.org/epub/301/spec/epub-publications.html#refRFC3987)。不过，不要求阅读系统落实本IRI。

## 包元数据词汇  
### 概述 
本节是说明 

下面各节既定义一组用于包元数据的属性，同时也构成可引用的词汇。这些词汇就是本规范保留的默认词汇（[default vocabulary](http://idpf.org/epub/301/spec/epub-publications.html#sec-metadata-default-vocab)），用于包元数据里无前缀的术语。

通过基础IRI http://idpf.org/epub/vocab/package/# 可以引用本词汇里定义的属性。

     注：下面各节的属性用法例子取自metadat和meta例子。更完整的上下文请参考那些例子。

### 元数据meta的属性 

meta元素的各属性，通过提供额外的细节来增强Rendition的元数据。

这些属性必须指向它们在[refines]( http://www.idpf.org/epub/301/spec/epub-publications.html#attrdef-meta-refines)（meta的子元素）属性里添加的表达式或资源。

下表详细列出可用的属性。  

#### 出版物  

	alternate-script   
	说明：	alternate-script属性提供一个备用表达式，用于xml:lang属性确定的语言和脚本里的相关的属性值。  
			此属性通常附加到creator和title属性，用于国际化目的。     
	许可值：	xsd:string      
	总数：	在元数据段：0或多个；附到其它元数据：0或多个。      
	延伸:		所有属性   
	例子:  
```<meta refines="#creator" property="alternate-script" xml:lang="ja">村上 春樹</meta>```

	Belongs-to-collection   
	说明：	Belongs-to-collection属性确定EPUB出版物所属集合（collection）的名称。一个EPUB出版物可以属于一个或者多个集合。  
			借助于refines属性，也可以指明某个集合自身是另一个集合的成员。  
	 	为了允许阅读系统组织集合并且避免撞名（即不相关的集合有近似的名字，或者方便发行一个集合的不同版本），应该提供一个标示符唯一地确认集合的实例。  
	 	集合可以通过附加一个collection-type属性来更加精确地定义自己的性质。  
	 	可以通过附加一个group-position属性来提供EPUB出版物在集合里的位置。   
	许可值：	xsd:string      
	总数：	在元数据段：0或多个；附到其它元数据：0或多个。      
	延伸:		适用于EPUB出版物，也可以精细化自己的实例   
	例子:  
```
<meta property="belongs-to-collection" id="c01">The New French Cuisine Masters</meta>
<meta refines="#c01" property="collection-type">series</meta>
<meta refines="#c01" property="dcterms:identifier">urn:uuid:11111111-2222-3333-4444-555555555555</meta>

<meta property="belongs-to-collection" id="c02">Harry Potter</meta>
<meta refines="#c02" property="collection-type">set</meta>
<meta refines="#c02" property="group-position">2</meta>
<meta refines="#c02" property="dcterms:identifier">urn:uuid:99999999-8888-7777-6666-555555555555</meta>   

```
	collection-type   
	说明：	collection-type指明集合的形式或者性质。  
	 	当collection-type值取自代码项或者其它正式的序列，应该附加scheme属性以确定其来源。  
	 	如果没有指定scheme，阅读系统应该认识下面的集合类型值：  
	 			Series  
	 				相关作品的序列，形式上作为一组来确定。典型的例子是不同时期单独发表的作品，末端开发。  
	 			Set  
	 				作品的有限集合，一起构成单个知识单元。尤其是一起发表可以作为单元出售。    
	许可值：	xsd:string      
	总数：	在元数据段：0或多个；附到其它元数据：0或1个。      
	延伸:		Belongs-to-collection   
	例子:  
```
<meta property="belongs-to-collection" id="c02">Harry Potter</meta>
<meta refines="#c02" property="collection-type">set</meta>  

```

	 display-seq  
	 	说明:	display-seq属性指示一个数字位置，在此位置把当前的属性相对于同样metadata属性显示出来（即，指明多个titles的渲染顺序）。    
	 	当一组成员不都附有display-seq属性时，只对标记有顺序的进行渲染。  
	 许可值:      xsd:unsignedInt  
	 总数:    在元数据段：0或多个；附到其它元数据：0或1个  
	 延伸：    所有属性  
	 例子:  
```
<meta refines="#t2" property="display-seq">1</meta>   
```
	file-as   
	说明: 	file-as属性提供相关属性的规范化格式，用于排序。   
	许可值：   xsd:string  
	总数：    在元数据段：0或多个；附到其它元数据：0或1个   
	 延伸：    所有属性  
	 例子：  
```
<meta refines="#creator" property="file-as">Murakami, Haruki</meta>  
```

	 group-position  
	 	说明： 	group-position属性指示出版物（无论是否都是EPUB）在同组作品中相对其它作品的数字位置。  
	 	group-position属性可以附到任何生成新组的元数据属性，但是最典型的还是和belongs-to-collection属性相关。  
	 	一个出版物可以属于不止一个group。  
	 许可值：单个xsd:unsignedInt，或一系列小数点分开的数字（如1，2.2.1）。  
	 总数：		在元数据段：0或多个；附到其它元数据：0或1个  
	 延伸：	所有属性  
	 例子：  
```
<meta refines="#t3" property="group-position">2</meta>  
```

	 identifier-type  
	 说明： identifier-type属性指示identifier的形式或性质。  
	 	当从代码清单或哈希提取identifier-type属性值的时候，应加上[scheme]( http://idpf.org/epub/301/spec/epub-publications.html#attrdef-meta-scheme)以确定其来源。  
	  许可值:   xsd:string  
	 总数:   在元数据段：0或多个；附到其它元数据：0或1个   
	 延伸：  identifier  
	 例子  
```
 <meta refines="#src-id" property="identifier-type" scheme="onix:codelist5">15</meta>  
```

	 meta-auth   
	 说明: meta-auth属性提供包元数据实例的作者名称。  
	 许可值: xsd:string  
	 总数: 在元数据段：0或多个；附到其它元数据：0或1个   
	 延伸：  identifier  
	 例子  
```
<meta refines="isbn-id" property="meta-auth" id="meta-authority-01">Metadata Authority Inc.</meta>  
```

	 Role 
	说明: role属性描述creator或contributor所进行的工作的性质(如，此人是作者还是编辑）。  
	 许可值: xsd:string  
	 总数: 在元数据段：0或多个；附到其它元数据：0或1个   
	 延伸：  contributor, creator  
	 例子           
 ```
<meta refines="#creator" property="role" scheme="marc:relators">aut</meta>  
```

	 Source-of  
	说明: EPUB出版物的给定[Rendition]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-rendition)所保留的资源，其出自何处由source-of属性指明一个独特的方面。  
	 	本规范定义一个值pagination，用于指明所引用的[source]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-opf-dcsource)元素，乃是内容里面所定义的[pagebreak]( http://www.idpf.org/epub/vocab/structure/epub30-vocab-structure.html#pagebreak)属性的来源。   
	 许可值: pagination  
	 总数: 在元数据段：0或多个；附到其它元数据：0或1个   
	 延伸：source    
	 例子           
 ```
<meta refines="#isbn" property="source-of">pagination</meta>   
```

	 title-type   
	   说明：  title-type属性指明title的性质或形式。当从代码清单或哈希提取title-type属性值的时候，应加上[scheme]( http://idpf.org/epub/301/spec/epub-publications.html#attrdef-meta-scheme)以确定其来源。  
	 	在没有指定scheme的时候，阅读系统应该能识别下列title类型值：main、subtitle、short、collection、edition和expanded。    
	许可值  ：   xsd:string       
	总数    :   在元数据段：0或多个;附到其它元数据：0或1个   
	延伸    :	title      
	例子   
``` 
<meta refines="#title" property="title-type">main</meta>  
```

## 渲染（Rendering）  

	 Rendition:flow   
	   说明：指定作者所希望的阅读系统处理内容（的顺序）。   
	许可值  :paginated|scrooled-contious|scrolled-doc|auto。默认值是auto。  
	总数：0或1个   
	延伸：为给定的rendition设置全局值。不得使用refines属性在meta标签上进行设置。  
	例子   
``` 
<meta property="rendition:flow">scrolled-doc</meta>   
```

	 Rendition:flow   
	   说明：指定作者所希望的阅读系统处理内容（的顺序）。   
	许可值  :paginated|scrooled-contious|scrolled-doc|auto。默认值是auto。  
	总数：0或1个   
	延伸：为给定的rendition设置全局值。不得使用refines属性在meta标签上进行设置。  
	例子   
``` 
<meta property="rendition:flow">scrolled-doc</meta>   
```

	 Rendition:layout   
	   说明：指明所给定的rendition是流式的还是预分页的。   
	许可值  :pre-paginated|reflowable。默认值是reflowable。  
	总数：0或1个   
	延伸：为给定的rendition设置全局值。不得使用refines属性在meta标签上进行设置。  
	例子   
``` 

<meta property="rendition:layout">pre-paginated</meta>
   
```

	 Rendition:orientation   
	   说明：指定作者所希望的方向，给定的rendition渲染在这个方向。  
	许可值  :portrait|landscape|auto。默认值是auto。  
	总数：0或1个   
	延伸：为给定的rendition设置全局值。不得使用refines属性在meta标签上进行设置。  
	例子   
``` 
<meta property="rendition:flow">landscape</meta>   
```

	 Rendition:spread   
	   说明：指定希望阅读系统合成展开的行为，给定的rendition这样展开。  
	许可值：none|both|portrait|landscape|auto。默认值是auto。  
	总数：0或1个   
	延伸：为给定的rendition设置全局值。不得使用refines属性在meta标签上进行设置。  
	例子   
``` 
<meta property="rendition:spread">both</meta>   
```

	 Rendition:viewport   
	   说明：为预分页（[pre-paginated]( http://www.idpf.org/epub/301/spec/epub-publications.html#fxl-property-layout)）的XHTML和SVG内容文件所在的显示框指定CSS。   
	需要的值  : width=x, height=y   
	总数：没有refines属性：0或1个（[全局设置]( http://www.idpf.org/epub/301/spec/epub-publications.html#property-viewport-global)）；有refines属性：0或多个（[书脊改写](http://www.idpf.org/epub/301/spec/epub-publications.html#fxl-property-viewport-local)）   
	延伸：在没有refines属性时为给定的rendition设置全局值。否则用于从refines属性引来的itemref元素。   
	例子   
``` 
<meta property="rendition:viewport">width=1200, height=800</meta>  
```

         
### metadata的link的属性 
下表定义一些属性，以用于metadata的link元素的rel属性。 

› marc21xml-record


    说明    :	marc21xml-record属性说明引用的资源是MARC21记录[http://idpf.org/epub/301/spec/epub-publications.html#refMARC21XML [MARC21XML]]。

    总数    :    0个或1个

    延伸    :	仅仅适用于出版物。有[http://idpf.org/epub/301/spec/epub-publications.html#attrdef-link-refines refines]属性的时候不得使用。

    例子    :	<link rel="marc21xml-record" href="pub/meta/nor-wood-marc21.xml"/>


› mods-record

    说明    :	mods-record属性说明引用的资源是MODS记录[http://idpf.org/epub/301/spec/epub-publications.html#refMODS [MODS]]。

    总数    :    0个或1个

    延伸    :	仅仅适用于出版物。有[http://idpf.org/epub/301/spec/epub-publications.html#attrdef-link-refines refines]属性的时候不得使用。

    例子    :	<link rel="mods-record" href="pub/meta/nor-wood-mods.xml"/>


› onix-record

    说明    :	onix-record属性说明引用的资源是ONIX记录[http://idpf.org/epub/301/spec/epub-publications.html#refONIX [ONIX]]。

    总数    :    0个或1个

    延伸    :	仅仅适用于出版物。有[http://idpf.org/epub/301/spec/epub-publications.html#attrdef-link-refines refines]属性的时候不得使用。

    例子    :	<link rel="onix-record" href="pub/meta/nor-wood-onix.xml"/>


› xml-signature 

    说明    :	xml-signature属性说明引用的资源含有对相关属性或出版物的XML签名[http://idpf.org/epub/301/spec/epub-publications.html#refXMLDSIGCORE [XML DSIG Core]]。

    总数    :    0个或1个

    延伸    :	所有的属性。

    例子    :	<link refines="#meta-authority-01" rel="xml-signature" href="../META-INF/signatures.xml#MAI-Signature"/>


› xmp-record 

    说明    :	xmp-record属性说明引用的资源是XMP记录[http://idpf.org/epub/301/spec/epub-publications.html#refXMP [XMP]]。

    总数    :    0个或1个

    延伸    :	仅仅适用于出版物。有[http://idpf.org/epub/301/spec/epub-publications.html#attrdef-link-refines refines]属性的时候不得使用。

    例子    :	<link rel="xmp-record" href="pub/meta/nor-wood-xmp.xml"/>

### Manifest的item的属性 
下表定义一些属性，以用于Manifest的item元素的properties属性。 


“应用于”：给定属性能够指定的出版物资源类型；

“基数”：在包文件范围内该属性能够出现的次数；

“用法”： 使用的条件。


› cover-image

    说明    :	cover-image属性把所描述的资源识别为封面图像。

    应用于  :     所有的[http://idpf.org/epub/301/spec/epub-publications.html#tbl-core-media-types raster and vector image types]。

    基数    :	0个或1个。

    用法    :	可选 


› mathml

    说明    :	mathml属性表示所描述的出版物资源有一个或多个MathML标记实例。

    应用于  :     EPUB内容文件（[http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub EPUB Content Documents]）。

    基数    :	0个或1个。

    用法    :	当且仅当满足上面的“说明”时必须设定。

   

› nav

    说明    :	nav属性表示所描述的出版物资源构成EPUB导航文件（[http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-nav EPUB Navigation Document]）。

    应用于  :     EPUB导航文件（[http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-nav EPUB Navigation Document]）。

    基数    :	0个或1个。

    用法    :	要求 



› remote-resources

    说明    :	remote-resources属性表示所描述的出版物资源包含一个或多个对位于EPUB容器外的其它资源的内部引用。(详细情况请看[http://idpf.org/epub/301/spec/epub-publications.html#sec-resource-locations Publication Resource Locations])

    应用于  :     所有具备内部引用能力的出版物资源（如HTML，SVG内容文件，EPUB样式表，媒体覆盖文件）。

    基数    :	0个或1个。

    用法    :	当且仅当满足上面的“说明”时必须设定。



› scripted

    说明    :     scripted属性表示所描述的出版物资源为[http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-scripted Scripted Content Document（脚本内容文件）]（即含有脚本文件和/或html5表单元素）。

    应用于  :     EPUB内容文件。

    基数    :	0个或1个。

    用法    :	当且仅当满足上面的“说明”时必须设定。


› svg

    说明    :     svg属性表示所描述的出版物资源有一个或多个SVG标记。

    应用于  :     [http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml XHTML Content Documents]，其值用于[http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-svg SVG Content Documents]。

    基数    :	0个或1个。

    用法    :	当且仅当满足上面的“说明”时必须设定。


› switch

    说明    :	switch属性表示所描述的出版物资源有一个或多个[http://idpf.org/epub/301/spec/epub-contentdocs.html#elemdef-switch epub:switch]元素的实例。

    应用于  :     [http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml XHTML Content Documents]。

    基数    :	0个或1个。

    用法    :	当且仅当满足上面的“说明”时必须设定。

只要是由item引用的资源与它们各自的定义相符合，就必须指定mathml, remote-resources, scripted, svg和switch属性。这些属性并不传递到加进资源的内容(如：通过HTML5的iframe元素)。 例如，如果非脚本化的XHTML内容文件入嵌脚本化的内容文件，仅仅是嵌入（有脚本的）文件的manifest的item properties属性才拥有scripted值。 


例子：

下例显示一个代表EPUB导航文件的manifest的item元素。

<item properties="nav" id="c1" href="c1.xhtml" media-type="application/xhtml+xml" />

下例显示一个代表出版物封面图像的manifest的item元素。

<item properties="cover-image" id="ci" href="cover.svg" media-type="image/svg+xml" />

下例显示一个代表脚本化内容文件的manifest的item元素，内容文件也含有嵌入的MathML。

<item properties="scripted mathml" id="c2" href="c2.xhtml" media-type="application/xhtml+xml" />

### spine的itemref的属性 
下表定义一些属性，以用于itemref的property属性。 

“基数”指的是在包文件范围内必须出现的次数；“用法”指的是使用的条件。


› page-spread-left

   说明    :	page-spread-left属性指示与item相关的EPUB内容文件的第一页是两页的左边。

   基数    :	0个或1个。

   用法    :	可选。不能将本属性指定给已经指定了page-spread-right属性的temref。 


› page-spread-right

   说明    :	page-spread-right属性指示与item相关的EPUB内容文件的第一页是两页的右边。

   基数    :	0个或1个。

   用法    :	可选。不能将本属性指定给已经指定了page-spread-right属性的temref。  


例子：

下例说明一副两页的地图如何在spine里进行指明。

<spine>
	<itemref idref="title"/>
	<itemref idref="ps-1-l" properties="page-spread-left"/>
	<itemref idref="ps-1-r" properties="page-spread-right"/>
	<itemref idref="toc"/>
	…
</spine>

# Publication Resources 出版物资源=
## 核心媒体类型  
 
下表列出了EPUB的3核心媒体类型。当出版资源符合核心媒体类型规范，它就是核心媒体类型的资源，可以不提供备选就直接用于出版物（更多信息请看[http://idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow Restrictions and Fallbacks(限制和备选)]）。


表中各列代表以下信息：

媒体类型(Media Type)

    MIME媒体类型[http://idpf.org/epub/301/spec/epub-publications.html#refRFC2046 [RFC2046]]用来表示在manifest给定的出版物资源。

内容类型定义(Content Type Definition)

    给定核心媒体类型资源必须符合的规范。

适用于(Applies to)

    媒体类型(Media Type)、内容类型定义(Content Type Definition)应用到的出版物资源类型。


EPUB核心媒体类型

 

媒体类型(Media Type)===内容类型定义(Content Type Definition)======适用于(Applies to)

图像类型
 image/gif ===============[GIF] ======================	GIF 图像
 image/jpeg ==============[JPEG]=======================	JPEG 图像
 image/png ===============[PNG] =======================	PNG 图像
 image/svg+xml ===========SVG 内容文件=================== SVG文件

应用类型
 application/xhtml+xml ======XHTML内容文件=========XHTML内容文件和EPUB导航文件
 application/x-dtbncx+xml====[OPF2]===============被取代的NCX
 application/vnd.ms-opentype=[OpenType]===========OpenType字体
 application/font-woff=======[WOFF] ==============WOFF fonts
 application/smil+xml =======[MediaOverlays30]====EPUB 媒体覆盖文件
 application/pls+xml ========[PLS] ===============Text-to-Speech (TTS)发音词典

声频类型 
 audio/mpeg===================[MP3] ================MP3 audio
 audio/mp4====================[AAC LC], [MP4] ========使用MP4容器的AAC LC 声频文件

文本类型
 text/css======================EPUB样式表 ===========EPUB 样式表
 text/javascript===============[RFC4329]=============脚本


     注：
     本规范没有将任何视频编解码器定义为核心媒体类型。请看上面的[http://idpf.org/epub/301/spec/epub-publications.html#note-video-codecs note in EPUB Publications — Reading System Conformance]以获取关于EPUB出版对视频编解码器支持的推荐信息。

## 限制与备选  
### 外来资源限制  
 
EPUB出版物的所有出版资源必须是核心媒体类型资源，或必须提供核心媒体类型备选。外来资源可以使用的情形、以及这些情形下提供核心媒体类型备选的要求和规则，详述如下。


EPUB内容文件的内在备选
    >外来资源可从EPUB内容文档中那些有明确内在备选机制的元素进行引用(如HTML5的object、canvas、audio和video元素)。
     在这些情况下，一个核心媒体类型资源必须通过给定元素的内在备选机制加以提供。
    >对于[HTML5]的video元素，poster属性所引用的图像和嵌在video元素的文本内容，都可以和video元素的内在备选一样视为有效的核心媒体类型备选。
     为了给不支持视频或给定视频格式的阅读系统提供一个可以最后诉求的备选，每出现一个video元素，都至少要提供一个这样的备选。
    >对于HTML5的audio元素，元素内嵌入的文字内容也被认为是一个有效的核心媒体类型备选。
     对于不支持音频的阅读系统，为了提供一个可以最后诉求的备选，每次出现audio元素，都应该包含文本内容的嵌入。
    >在这个版本，HTML5的track元素是个例外，不受核心媒体类型规则的限制：外来资源可以不提供核心媒体类型备选，直接通过track引用。


EPUB样式表的内在备选 
    >使用@font-face机制嵌入内容文件或EPUB样式表的字体可能是国外资源。阅读系统在为不受支持的字体确定备选的时候，必须使用[http://www.w3.org/TR/css3-fonts/#font-style-matching 字体样式匹配规则][CSS3Fonts]。


spine资源
    >外来资源可直接从spine的itemref元素引用，在这种情况下，必须提供[http://idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow-manifest Manifest fallbacks]。

### Manifest备选 

spine的itemref元素引用的每个出版物资源，只要不是EPUB内容文件，都应该为它们提供备选。


备选的提供用的是manifest里item元素的fallback属性，item元素代表出版物资源。fallback属性的IDREF [ [XML](http://idpf.org/epub/301/spec/epub-publications.html#refXML)]值应该落实到manifest里的另一个item。这个备选item本身可能指定另一个备选item，如此等等。  


从某个给定item的fallback属性开始的全部ID引用，它们按顺序排列的清单就是那个item的fallback链。备选链里面资源的顺序就是作者希望的备选顺序。 


阅读系统，如果不支持给定出版物资源的媒体类型，就应该通读fallback链，直到找到至少一个支持的资源，可以代替不受支持的资源。如果阅读系统支持fallback链里面的多个出版物资源，它可以根据那个资源的具体属性来选择，否则就应该执行作者希望的fallback顺序。  


fallback链必须包含至少一个EPUB内容文件，而且不得包含自循环，即不得自引用。 
 

备选也可能提供给属于EPUB内容文件的顶级内容文件。阅读系统可以选择利用这些备选，以便找到一个内容文件的最佳版本，渲染在给定的上下文里面。何时可以利用此功能的一个例子，是为脚本内容[http://idpf.org/epub/301/spec/epub-publications.html#refContentDocs3 [ContentDocs301]]提供备选的时候([http://idpf.org/epub/301/spec/epub-contentdocs.html#confreq-cd-scripted-flbk fallbacks for scripted content])。

## 出版资源位置   

  
所有出版资源都必须位于EPUB容器，除了以下的例外：

     >音频资源可放在容器里面或远程。
     >视频资源可放在容器里面或远程。

作者应该优先把音频和视频资源放在容器中，以允许用户没有网络也能够访问整个文稿。 


     注：
     不论给定资源是核心媒体类型资源还是外来资源，上面关于出版物位置的规则都适用。

     注： 
     EPUB出版物加进远程资源，是通过manifest里面item元素的remote-resources属性。

## XML合规条件  

所有基于XML的媒体类型出版物都必须满足下列限制要求：

*    它必须是符合[http://www.w3.org/TR/REC-xml-names/#Conformance Conformance of Documents]([http://idpf.org/epub/301/spec/epub-publications.html#refXMLNamespaces XMLNS])规定的XML1.0文件；
*    外部识别符[http://www.w3.org/TR/2008/PER-xml-20080205/#NT-ExternalID External identifiers]不得出现在文件类型声明里面[http://idpf.org/epub/301/spec/epub-publications.html#refXML [XML]]；
*    不得使用XInclude[http://idpf.org/epub/301/spec/epub-publications.html#refXInclude [XInclude]]；
*    必须按照UTF-8或UTF-16[http://idpf.org/epub/301/spec/epub-publications.html#refUnicode5 [Unicode]]编码。


不论所给的出版物资源是核心媒体类型资源，还是外来资源，都必须应用上面的限制。

# A.  Package Document Schema 包文件架构=

包文件的架构可以在 http://www.idpf.org/epub/30/schema/package-30.nvdl 得到。


该架构是规范性的。 

    注：
    使用该架构来进行验证，需要支持[http://idpf.org/epub/301/spec/epub-publications.html#refNVDL [NVDL]]、[http://idpf.org/epub/301/spec/epub-publications.html#refRelaxNG [RelaxNG]]和[http://idpf.org/epub/301/spec/epub-publications.html#refISOSchematron [ISOSchematron]]的处理程序。
    然而要注意，NVDL的架构层可以用嵌入的RELAX NG和单独的ISO Schematron schemas换成一个多关验证。

# B. application/oebps-package+xml 媒体类型
 
本附录为EPUB包文件注册application/oebps-package+xml媒体类型。包注册取代[http://idpf.org/epub/301/spec/epub-publications.html#refRFC4839 RFC4839]。 


包文件是描述EPUB出版物的XML文件，它指定出版物里面的资源，也提供元数据信息。包文件及其相关标准由IDPF维护和定义。



MIME media type name媒体类型名称:
    application

MIME subtype name子类名称:
    oebps-package+xml

Required parameters要求的参数:Open Packaging Format 2.0.1规范，后者在：
   无

Optional parameters可选参数:
   无

Encoding considerations编码考虑:
    包文件是UTF-8、UTF-1编码的XML。 

<b>Security considerations安全考虑:</b>

包文件包含符合XML1.0规范、构造良好的XML。 

显然，可以加塞恶意文件，比如包含异常数据。绝大部分XML解析器都通过强化规范来免受攻击。 

所有读取包文件的处理程序都应该严格检查提取数据的大小和合法性。 

EPUB出版物3.0标准目前没有在包文件格式里提供加密、签字或授权。

交互可操作性考虑:
    无

已出版的规范:
    本媒体类型注册是用于EPUB包文件，说明见[http://www.idpf.org/epub/301/spec/epub-publications.html EPUB Publications 3.0 specification]（EPUB出版物3.0标准）。 
    EPUB出版物3.0规范取代[http://idpf.org/epub/20/spec/OPF_2.0.1_draft.htm Open Packaging Format 2.0.1规范]，它也使用application/oepbs-package+xml媒体类型。 
 
使用本媒体类型的应用程序：
    本媒体类型广泛应用于EPUB格式的电子书的发行。下面的应用清单未囊括所有的。 
        Adobe Digital Editions
        Aldiko
        Azardi
        Apple iBooks
        Barnes & Noble Nook
        Calibre
        Google Books
        Ibis Reader
        MobiPocket reader
        Sony Reader
        Stanza

其它信息:

    Magic number(s)魔术数字:
        无

    File extension(s)文件扩展名:
        .opf

    Macintosh文件类型码，Macintosh File Type Code(s):
        TEXT

    碎片识别符，Fragment Identifiers:
        IDPF在http://idpf.org/epub/linking/对注册的连接方案进行维护。有些方案定义解决到application/oebps-package+xml文件的自定义碎片识别符。 

更多信息的联系人和电子信箱：

    William McCoy, bmccoy@idpf.org

用途：

    普通 

作者/变更控制人 

    International Digital Publishing Forum (http://www.idpf.org)

# C. 致谢与贡献者
# 参考文献

[[category:EPUB]]
