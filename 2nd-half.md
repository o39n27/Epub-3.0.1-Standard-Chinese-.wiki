### metadata的link的属性   

下表定义一些属性，以用于metadata的link元素的rel属性。 

用作metadata的[link]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-link-elem)元素[rel]( http://www.idpf.org/epub/301/spec/epub-publications.html#attrdef-link-rel)属性的各个属性，定义在[Link Relationships Vocabulary]( http://www.idpf.org/epub/vocab/package/link/)规范里。  

### Manifest的item的属性   

下表定义一些属性，用于Manifest的item元素的properties属性。  
“应用于”域：给定属性能够指定的出版物资源类型；  
“基数”域：在包文件范围内该属性能够出现的次数；  
“用法”域： 使用的条件。  

› cover-image

说明    :	cover-image属性把所描述的资源识别为封面图像。  
应用于  :     所有raster and vector image 类型。  
[raster and vector image types]( http://idpf.org/epub/301/spec/epub-publications.html#tbl-core-media-types)。  
基数    :	0个或1个。
用法    :	可选   

› mathml  

说明    :	mathml属性表示所描述的出版物资源有一个或多个MathML标记实例。  
应用于  :     EPUB内容文件（EPUB Content Documents）。  
[EPUB Content Documents](http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub)  
基数    :	0个或1个。  
用法    :	当且仅当满足上面的“说明”时必须设定。  
   
› nav  

说明    :	nav属性表示所描述的出版物资源构成给定rendition的EPUB导航文件（EPUB Navigation Document）。  
[EPUB Navigation Document]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-nav)  


应用于  :     EPUB导航文件（EPUB Navigation Document）。  
[EPUB Navigation Document]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-nav)  
基数    :	1个。  
    用法    :	要求   

› remote-resources

说明    :	remote-resources属性表示所描述的出版物资源包含一个或多个对位于EPUB容器外的其它资源的内部引用。（详细情况请看Publication Resource Locations）。  
[Publication Resource Locations]( http://idpf.org/epub/301/spec/epub-publications.html#sec-resource-locations)  
应用于  :     所有具备内部引用能力的出版物资源（如HTML，SVG内容文件，EPUB样式表，媒体覆盖文件）。  
基数    :	0个或1个。  
用法    :	当且仅当满足上面的“说明”时必须设定。  

› scripted

说明    :     scripted属性表示所描述的出版物资源为Scripted Content Document 。
[Scripted Content Document]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-scripted) （脚本内容文件，即含有脚本文件和/或html5表单元素）。  
应用于  :     EPUB内容文件。  
基数    :	0个或1个。  
用法    :	当且仅当满足上面的“说明”时必须设定。  

› svg

说明    ：svg属性表示所描述的出版物资源有一个或多个SVG标记实例。  
如果SVG标记直接包含在资源里，则必须设置本属性。如果SVG标记是从资源引用而来（如引自HTML5的img对象，或者 是iframe元素），则可以设置本属性。  
应用于  ：XHTML Content Documents，其值用于SVG Content Documents。  
[XHTML Content Documents](http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml)；[SVG Content Documents]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-svg)。  
基数    :	0个或1个。  
用法    :	当且仅当满足上面的“说明”时必须设定。  

› switch

说明    :	switch属性表示所描述的出版物资源有一个或多个[epub:switch]元素的实例。  
[epub:switch]( http://idpf.org/epub/301/spec/epub-contentdocs.html#elemdef-switch)  
应用于  :     [XHTML Content Documents]( http://idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml)。  
基数    :	0个或1个。  
用法    :	当且仅当满足上面的“说明”时必须设定。  
只要是由item引用的资源与它们各自的定义相符合，就必须指定mathml, remote-resources, scripted, svg和switch属性。这些属性并不传递到加进资源的内容(如：通过HTML5的iframe元素)。 例如，如果非脚本化的XHTML内容文件入嵌脚本化的内容文件，仅仅是嵌入（有脚本的）文件的manifest的item properties属性才拥有scripted值。  

例子：

下例显示一个代表EPUB导航文件的manifest的item元素。  
```
<item properties="nav" id="c1" href="c1.xhtml" media-type="application/xhtml+xml" />  
```

下例显示一个代表出版物封面图像的manifest的item元素。   
```
<item properties="cover-image" id="ci" href="cover.svg" media-type="image/svg+xml" />  
```

下例显示一个代表脚本化内容文件的manifest的item元素，内容文件也含有嵌入的MathML。  
```
<item properties="scripted mathml" id="c2" href="c2.xhtml" media-type="application/xhtml+xml" />  
``` 

### spine的itemref的属性   

下表定义一些属性，以用于itemref的property属性。   
“基数”指的是在包文件范围内必须出现的次数；“用法”指的是使用的条件。  

› rendition:align-x-center  

说明    :	指示给定的书脊（spine）应该在视口或者展开（spread）里水平居中。  
基数    :	0个或多个。  
用法    :	可选。  

› rendition:flow-auto  

说明    :	指示作者没有倾向于如何展开内容   
基数    :	0个或多个。  
用法    :	可选。如果itemref指定了rendition:flow-paginated,rendition:flow-scrolled-continuous，或者rendition:flow-scrolled-doc属性，就不能够把本属性指定给它。  

› rendition:flow-paginated  

说明    :	指明作者希望对内容流进行动态分页。  
基数    :	0个或多个。  
用法    :	可选。如果itemref指定了rendition:flow-auto,rendition:flow-scrolled-continuous，或者rendition:flow-scrolled属性，就不能够把本属性指定给它。  

› rendition:flow-scrolled-continuous  

说明    :	指明作者希望对内容流滚屏，并且连续滚屏本属性的后续spine项目。  
	滚屏的方向定义为相对于块流动的方向（CSS3WritingModes），这里的块指的是由itemref元素引用而来的XHTML内容文件的root元素。  
[CSS3WritingModes](http://www.idpf.org/epub/301/spec/epub-publications.html#refCSS3WritingModesModule)  
基数    :	0个或多个。  
用法    :	可选。如果itemref指定了rendition:flow-auto,rendition:flow-scrolled-paginated，或者rendition:flow-scrolled-doc属性，就不能够把本属性指定给它。  

› rendition:flow-scrolled-doc  

说明    :	指明作者希望对内容流滚屏，并且具有这个属性的每个书脊（spine）项目要作为分开的滚屏文件进行渲染。  
基数    :	0个或多个。  
用法    :	可选。如果itemref指定了rendition:flow-auto,rendition:flow-scrolled-continuous，或者rendition:flow-paginated属性，就不能够把本属性指定给它。  

› rendition:layout-pre-paginated  
说明    :	指明给定的书脊（spine）项是预分页的。  
基数    :	0个或多个。  
用法    :	可选。如果itemref指定了rendition: layout-reflowable属性，就不能够把本属性指定给它。  

› rendition:layout-reflowable  

说明    :	指明给定的spine项是流式的。  
基数    :	0个或多个。  
用法    :	可选。指定了rendition: layout-pre-paginated属性的itemref，就不能够把本属性指定给它。

› rendition:orientation-auto  

说明    :	指明阅读系统可以决定spine项目的朝向。  
基数    :	0个或多个。  
用法    :	可选。指定有rendition:orientation-landscape或者rendition:orientation-portrait属性的itemref，就不能够把本属性指定给它  

› rendition:orientation-landscape  
说明    :	指明给定的spine项目必须水平展现。  
基数    :	0个或多个。  
用法    :	可选。指定了rendition: layout-pre-paginated属性的itemref，就不能够把本属性指定给它。  

› rendition:orientation-portrait  
说明    :	指明给定的spine项目必须垂直展现。  
基数    :	0个或多个。  
用法    :	可选。指定有rendition:orientation-landscape，rendition:orientation-auto属性的itemref，就不能够把本属性指定给它。   
› rendition:page-spread-center  

说明    :	指明把合成展开里面的内容文件强制性放置。  
基数    :	0个或多个。  
用法    :	可选。指定了page-spread-right，page-spread-left属性的itemref，就不能够把本属性指定给它。  


› page-spread-left  

说明    :	page-spread-left属性指示与item相关的EPUB内容文件的第一页是两页的左边。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了page-spread-right或者是rendition:page-spread-center属性的itemref。 

› page-spread-right

说明    :	page-spread-right属性指示与item相关的EPUB内容文件的第一页是两页的右边。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了page-spread-left或者是rendition:page-spread-center属性的temref。  

› rendition:spread-auto  

说明    :	指明阅读系统可以决定何时对spine项目做合成展开。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了rendition:spread-portrait,rendition:spread-landscape,rendition:spread-both或者是rendition:spread-none属性的itemref。   

› rendition:spread-both  

说明    :	指明阅读系统对spine项目应该按照水平和垂直的朝向进行合成展开。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了rendition:spread-portrait,rendition:spread-landscape,rendition:spread-auto或者是rendition:spread-none属性的itemref。
› rendition:spread-landscape  
说明    :	指明阅读系统对spine项目的展开，只有在水平的时候进行合成展开。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了rendition:spread-portrait,rendition:spread-both,rendition:spread-auto或者是rendition:spread-none属性的itemref。  

› rendition:spread-none

说明    :	指明阅读系统对spine项目不得进行合成展开。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了rendition:spread-portrait,rendition:spread-both,rendition:spread-auto或者是rendition:spread-landscape属性的itemref。  

› rendition:spread-portrait  

说明    :	指明阅读系统对spine项目的展开，只有在垂直朝向的时候进行合成展开。  
基数    :	0个或多个。  
用法    :	可选。不能将本属性指定给已经指定了rendition:spread-landscape,rendition:spread-both,rendition:spread-auto或者是rendition:spread-none属性的itemref。  

例子：

下例说明一副两页的地图如何在spine里进行指明。  
```
<spine>
	<itemref idref="title"/>
	<itemref idref="ps-1-l" properties="page-spread-left"/>
	<itemref idref="ps-1-r" properties="page-spread-right"/>
	<itemref idref="toc"/>
	…
</spine>  
```

## 出版物渲染（Publication Rendering）  
### 通用属性  
#### 概要  
本节是说明性的。  
并不是所有的渲染信息都可以用EPUB的基本技术来表达。虽说XHTML和CSS提供了强大的布局能力，但就被渲染的文件而言，这些能力的范围还是有限的。  
本节定义一下通用属性，让作者可以表达包级别的渲染意图（即，惟有EPUB阅读系统才能够实施的）。如果某个阅读系统支持期待的渲染，这些属性使得用户可以看见内容以作者期待的方式展现出来。  

#### rendition:flow属性  
##### 用法  
当rendition:flow属性加在meta元素上面的时候，表明作者全局倾向于对内容流（作某个）处理（如，对所有的spine项目）。作者可以可以指定是偏向于动态分页还是滚屏。对滚屏内容，还可以指明连续的EPUB内容文件作为一个视点连续滚屏，还是每一个进行单独渲染（即，文件之间动态分页）。  
如果阅读系统支持指明的渲染（方式），它就应该使用这个方法来处理内容流。但是可以给用户一个改写渲染方式的选择。  
如果在metadata字段没有携带这个属性的meta元素，阅读系统必须默认auto是全局值。阅读系统只能支持这一个作为默认值。  
如果阅读系统支持rendition:layout属性，而且在spine项目上面rendition:layout的值已经被设置为pre-paginated，那么就应该忽略rendition:flow属性。  

##### 许可值  
定义了下列值供rendition:flow属性使用。  

	 Paginated  
	 	阅读系统应该动态分页所有的内容流。  
	 Scrolled-continuous  
	 	阅读系统渲染内容文件的方式是：内容流是滚屏的，给定rendition所代表的EPUB出版物则按照一个连续滚屏挨个展现spine项目。本地改写的情形例外。  
[Locally overridden](http://www.idpf.org/epub/301/spec/epub-publications.html#layout-property-flow-overrides)（本地改写）  
	 Scrolled-doc  
	 	阅读系统渲染内容文件的方式是：内容流是滚屏的，而每个spine项目则是单独作为一个滚屏文件。  
	 Auto  
	 作者对内容流（的方向）没有偏好。阅读系统渲染内容既可以按照自己的默认方法，也可以按照用户的偏好，只要可行就好。  

	 例子  

下面的例子演示作者的意图是，用分页渲染，目录滚屏。  

```
<metadata>
    <meta property="rendition:flow">paginated</meta>
</metadata>

<spine>
    <itemref idref="toc" properties="rendition:flow-scrolled-doc"/>
    <itemref idref="c01"/>
</spine>   
```

##### spine改写  

可以在spine的itemref元素上面本地指定rendition:flow-auto，rendition:flow-paginated，rendition:flow-scrolled-continuous，rendition:flow-scrolled-doc和属性。这样的话，给定spine的全局值就要被改写。  

#### rendition:align-x-center属性  

当spine项目设有[rendition:align-x-center]( http://www.idpf.org/epub/301/spec/epub-publications.html#align-x-center)属性的时候，就表明渲染的内容应该在视口或者展开内水平居中。这个属性不影响spine项目的渲染，（影响的）只是在内容框架里面的放置（方式）。  
对于流式内容，支持该属性的阅读系统必须居中每个虚拟页面。  
当不支持本属性或者没有指定的时候，本规范的这个版本没有定义一个默认的渲染行为。阅读系统可以按照自己的设计来渲染spine项目。  

	 	注  
	 	开发本属性的初衷，主要是为了处理Naka-Tobira(中扉，下节标题页)，因为在内容渲染里面没有可靠的居中对齐控制。当然，随着CSS对分页媒体的演进，这个属性也许有一天被废除。建议作者可以的话尽量使用CSS解决问题。  

### Fixed-layout属性  
#### 概要  

本节是说明性质的  

和纸质书或者PDF文件不一样，EPUB文件的设计就是为了变化。文件内容为了适合屏幕尺寸或者用户的需要而流动。正如[Rendering and CSS](http://www.idpf.org/epub/301/spec/epub-overview.html#sec-rendering)（渲染与CSS）里说的，“内容展现应该适用于用户，而不是反过来”  

遗憾的是这个原则不能够普适于所有的文件类型。时不时内容与设计交织到没法分开。对外观稍微一改就要改变意思的危险，甚至是完全失去了意义。在内容不适合流式的情况下，固定格式文件让作者对表达EPUB有更大的控制余地。  
本节定义了一组元数据属性，它们允许在EPUB3的环境下对固定格式文件做期待的渲染行为进行陈述性表达。  

	 	注  
	 	对于固定格式内容，EPUB3支持多重表达机制。当固定格式内容成为必要的时候，作者选择何种机制取决于许多因素，包括预期的精度、文件大小、可访问性等等。本节不尝试强行规定作者对机制的选择。   
#### rendition:layout属性  
##### 用法  
当rendition:layout属性指定给meta因素后，就表明对整个EPUB出版物（即所有的spine项目）实施分页或者流式布局风格（reflowable layout style）。  
如果在metadata字段没有携带这个属性的meta元素，阅读系统就必须假设reflowable是默认值。  
要是rendition:layout属性被设置为pre-paginated，阅读系统在渲染合成展开（[Synthetic Spreads](http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-synthetic-spread)）的时候，就不得在相邻内容块之间不能够留空。  
当该属性把某个spine项目设置为pre-paginated，其内容尺寸必须按照固定格式文件（[Fixed-Layout Documents]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-fixed-layouts)）里面的规定加以设置。  

	 	注  
	  		为了让阅读系统优化渲染效果，需要另外在包元数据里给出尺寸。具体做法请见[rendition:viewport property]( http://www.idpf.org/epub/301/spec/epub-publications.html#fxl-property-viewport)。  

##### 许可值  
定义了下面的一些值供rendition:layout属性使用：  

	 Reflowable  
	 给定rendition不是预分页的。渲染的时候阅读系统可以动态分页。  
	
	 Pre-paginated  
	 给定rendition是预分页的。渲染的时候阅读系统必须给每个spine的itemref生成一页。  

	 	注：  
	 	典型说，阅读系统要限制或者拒绝对预分页的文件使用用户/用户代理的样式表。原因在于，由于这些文件的内在属性，动态地改变样式极有可能产生意想不到的后果。作者在选择使用预分页而非流式内容的时候，应该考虑到这些限制带给可用性还有可访问性的负面影响。相关信息请参考W3C对用户代理访问指南（[Guideline 1.4 - Provide text configuration](http://www.w3.org/TR/UAAG20/#gl-text-config)）。  

栗子：  

下面的栗子演示纯固定格式内容，使用[MediaQueries]( http://www.idpf.org/epub/301/spec/epub-publications.html#refMediaQueries)为三类不同的设备设不同的样式表。  

	 Package Document  
```
<meta property="rendition:layout">pre-paginated</meta>   
```

	 XHTML  
``` 
<head>
    <meta name="viewport" content="width=1200, height=900"/>
	
    <link rel="stylesheet" href="eink-style.css" media="(max-monochrome: 3)"/>
    <link rel="stylesheet" href="skinnytablet-style.css" media="((color) and
        (max-height:600px) and (orientation:landscape), (color) and (max-width:600px)
        and (orientation:portrait))"/>
    <link rel="stylesheet" href="fattablet-style.css" media="((color) and
        (min-height:601px) and (orientation:landscape), (color) and (min-width:601px)
        and (orientation:portrait)"/>	
</head>   
```
	 注：  
	注意Media Queries 只是作用于用于文件的样式表。Viewport的meta标签里面设置的内容尺寸是静态的。  

##### spine overrides改写  
可以把rendition:layout-pre-paginated 和 rendition:layout-reflowable属性本地指定到spine的itemref元素。在此情况下，给定spine的全局值被改写。  

#### rendition:orientation属性  
##### 用法  
在rendition:orientation属性指定给一个meta元素的时候，表明期待的朝向全局应用于给定的rendition（即所有的spine项目）。  
如果在metadata字段没有携带这个属性的meta元素，阅读系统必须默认auto是全局值。  
##### 许可值  
定义了下面的一些值供rendition: orientation属性使用：  
	 Landscape 
	 给定的rendition预期水平渲染；  
	 Portrait  
	 给定的rendition预期垂直渲染；  
	Auto  
	给定的rendition没有朝向约束。  

除非给定的值是auto，支持多朝向的阅读系统应该把期待的朝向转达给用户。达成目的的手段因实施而异。  

栗子  

下面的栗子演示不打算做合成展开的纯固定格式内容，并且锁定水平朝向。  
```
<metadata>
    <meta property="rendition:layout">pre-paginated</meta>
    <meta property="rendition:spread">none</meta>
    
    <meta property="rendition:orientation">landscape</meta>
</metadata>   
```

##### spine改写  
可以把rendition:orientation-landscape , rendition:orientation-portrait 和 rendition:orientation-auto属性本地指定到spine的itemref元素。在此情况下，给定spine的全局值被改写。    


#### rendition:spread属性  
##### 用法  
在rendition:spread属性指定给一个meta元素的时候，表明期待的合成展开全局地应用于给定的rendition（即所有的spine项目）。  
如果在metadata字段没有携带这个属性的meta元素，阅读系统必须默认auto是全局值。  
##### 许可值  
定义了下面的一些值供rendition: orientation属性使用：  
	 None  
	 阅读系统不得在合成展开里加入spine项目；  
	 Landscape 
	 只有设备处于水平朝向的时候，阅读系统才应该对spine项目做合成展开；  
	 Portrait  
	 只有设备处于垂直朝向的时候，阅读系统才应该对spine项目做合成展开；  
	 Both  
	不论设备处于何朝向，阅读系统应该做合成展开；
	 Auto  
	 没有明确定义合成展开行为。作为优化过程中利用显示面积的一部分，阅读系统可以在特定或者全部的设备朝向进行合成展开。  

	 注  
	 	在XHTML和CVG内容文件里使用合成展开的时候，通过[viewport meta element]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-fxl-icb-xhtml)和[viewBox attribute]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-fxl-icb-svg)给出的尺寸分别代表展开里一页的尺寸。  

	 注  
 	在关于怎么样用page-progress-direction 属性来告示全局流动方向，以及在内容文件里面的局部page-progress-direction，请参考[spine]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-spine-elem)。  

栗子  

下面的栗子演示打算在水平朝向做合成展开的纯固定格式内容，并且在垂直朝向没有展开。  
``` 
<metadata>
    <meta property="rendition:layout">pre-paginated</meta>
    <meta property="rendition:spread">landscape</meta>
</metadata>   
```
下面的栗子演示一个带单独固定布局标题页面的流式内容，如果设备可以进行合成展开，其中的固定布局页意在展开在右侧。  
```
<metadata>
    <meta property="rendition:layout">reflowable</meta>
    <meta property="rendition:spread">auto</meta>
</metadata>

<spine>
    <itemref idref="titlepage" properties="page-spread-right rendition:layout-pre-paginated"/>
</spine>   
```

##### spine改写  
可以把rendition:orientation-landscape , rendition:orientation-portrait 和 rendition:orientation-auto rendition:spread-landscape , rendition:spread-portrait , rendition:spread-both , rendition:spread-auto 和 rendition:spread-none属性本地指定到spine的itemref元素。在此情况下，给定spine的全局值被改写。  

#### rendition:page-spread-*属性  
阅读系统渲染合成展开的时候，填充展开的默认行为是：在下一个可用的空白视口里布置下一个EPUB内容文件。此处，“下一个可用视口”是由给定的页面行进方向（page progression direction）确定的，或者是内容文件内部的本地声明确定的。通过在书脊元素itemref上提供page-spread-left , page-spread-right 或者是rendition:page-spread-center属性，作者可以强制性在具体的视口放置文件，因此改写自动填充的行为。  

page-spread-left属性表明给定的spine项目应该渲染在展开的左手。page-spread-right应该是右手。rendition:page-spread-center表明应该改写合成展开，在单个视口做居中渲染。  

page-spread-left , page-spread-right 或者是rendition:page-spread-center属性属性既可以用于预分页也可以用于流式内容。而且只是在阅读系统可以生成合成展开的时候适用。  

不论（[CSS2.1]( http://www.idpf.org/epub/301/spec/epub-publications.html#refCSS21)的）page-break-before属性给XHTML内容文件设置了啥值，都以page-spread*属性为准。  

	 注 
	 	rendition:page-spread-center属性的出现，并不改变视口的尺寸。尤其是，它并不表示应该按照整个展开的尺寸来生成一个视口。要保证常规展开和居中（单页）展开的缩放比例的一致性，这一点很重要。  

如果pre-paged项目之后跟一个reflowable（流式）spine，在缺乏page-spread-*属性值的时候，后者应该在下一页开始（依page-progression-direction的定义）。如果流式spine项目有一个page-spread-*规定，就得执行它（即插入一个空白页）。  

类似的，如果预分页的spine项目跟在流式项目后面，在缺乏page-spread-*属性值的时候，后者应该在下一页开始（依page-progression-direction的定义）。如果预分页spine项目有一个page-spread-*规定，就得执行它（即插入一个空白页）。  

	 栗子  
	 下面的栗子演示一个具有两页固定格式居中的流式内容，预期在任意设备上面使用合成展开加以渲染。  
```
<spine page-progression-direction="ltr">
    …
    <itemref idref="center-plate-left" properties="rendition:spread-both page-spread-left"/>
    <itemref idref="center-plate-right" properties="rendition:spread-both page-spread-right"/>
    …
</spine>  
```
注意，对于没有定义的rendition的其它（流式）部分，作者是左手展开行为。原因在于，rendition:spread的值默认初始化为auto。  
下面的栗子演示固定格式内容，此处如果使用合成展开，则必须禁用它，代之以居中版。  
```
<metadata>
    <meta property="rendition:layout">pre-paginated</meta>
    <meta property="rendition:spread">auto</meta>
</metadata>
<spine>
    <itemref idref="center-plate" properties="rendition:page-spread-center"/>
</spine>  
```
注意，rendition:spread声明的none表达式在居中项目上是不需要的，理由是，rendition:page-spread-center属性已经阐明了作废合成展开的语义。  

#### rendition:viewport属性   

对于rendition:layout属性被设置为pre-paginated的XHTML和SVG内容文件，rendition:viewport属性可以让作者为它们在ICB（初始包含块）（[CSS2.1]( http://www.idpf.org/epub/301/spec/epub-publications.html#refCSS21)）里表达CSS。属性值必须是width=x, height=y格式。其中的x、y分别是CSS里面ICB的宽度和高度的像素（[CSS2.1]( http://www.idpf.org/epub/301/spec/epub-publications.html#refCSS21)）。数值的表达顺序不重要。  
rendition:viewport属性并不取代固定格式文件（[Fixed-Layout Documents]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-fixed-layouts) ）里定义的ICB表达机制。本属性只是一个补充，让阅读系统可以优化渲染。内容里表达的尺寸和包元数据里表达的尺寸不得冲突。  

如果rendition:viewport属性不加refines属性就指定给meta元素，就是为EPUB出版物定义全局ICB（例如，所有的预分页XHMTL和SVG内容文件）。 
 
如果rendition:viewport属性附加refines属性指定给meta元素，就表示仅仅为引用的EPUB出版物定义ICB。如果设置有全局值，就要改写它。Refines属性不得直接引用manifest元素的item值，如果设置了引用XHTML和SVG内容文件的itemref书脊元素，那么refines属性必须引用这个itemref。  

如果所应用到的spine书脊项目的rendition:layout属性没有设置为pre-paginated，阅读系统就应该忽略这个属性。阅读系统也必须忽略非XHTML或者SVG内容文件书脊项目上面的本属性。  

	 栗子  
	  下面的栗子演示如何为所有的spine项目尺寸，仅仅是改写封面。  

```
<metadata>
    <meta property="rendition:layout">pre-paginated</meta>
    <meta property="rendition:viewport">width=1200, height=900</meta>
    <meta property="rendition:viewport" refines="#cover-ref">width=600, height=1200</meta>
</metadata>

<spine>
    <itemref id="cover-ref" idref="cover"/>
    <itemref idref="c01"/>
</spine>   
```

# Publication Resources 出版物资源  
## 核心媒体类型  
 
下表列出了EPUB的3核心媒体类型。当出版资源符合核心媒体类型规范，它就是核心媒体类型的资源，可以不提供备选就直接用于出版物（更多信息请看[Restrictions and Fallbacks(限制和备选)]( http://idpf.org/epub/301/spec/epub-publications.html#sec-fallback-processing-flow)）。  

表中各列代表以下信息：  

媒体类型(Media Type)  

MIME媒体类型[RFC2046](http://idpf.org/epub/301/spec/epub-publications.html#refRFC2046)用来表示在manifest给定的出版物资源。  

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

![EPUB Core Media Types](http://imglf1.nosdn.127.net/img/RGwzN2lzcVJ2RGJRQU9rZWRGc0pPMjhBUDNJN1JURkxIMUY4OERRT05MNU1CS3NwSCtTdDBBPT0.png?imageView&thumbnail=500x0&quality=96&stripmeta=0&type=jpg)   


     注：  

本规范没有将任何视频编解码器定义为核心媒体类型。请看上面的[note in EPUB Publications — Reading System Conformance](http://idpf.org/epub/301/spec/epub-publications.html#note-video-codecs)以获取关于EPUB出版对视频编解码器支持的推荐信息。  

假如这些出版物资源没有包含在spine里，也没有从EPUB内容文件引用，IDPF有可能新的核心媒体类型。  

## 限制与备选（restrictions and fallbacks）  
### 外来资源限制  
 
EPUB出版物的所有出版资源必须是核心媒体类型资源，或必须提供核心媒体类型备选。外来资源可以使用的情形、以及这些情形下提供核心媒体类型备选的要求和规则，详述如下。  

EPUB内容文件的内在备选  
    >外来资源可从EPUB内容文档中那些有明确内在备选机制的元素进行引用(如HTML5的object、canvas元素，以及audio和video元素的source元素)。  
     在这些情况下，一个核心媒体类型资源必须通过给定元素的内在备选机制加以提供。
    >对于[HTML5]的video元素和audio元素，元素内部嵌入的流内容并不代表核心媒体类型的备选，但是可以加进来给那些不认识这些元素的老阅读系统（如EPUB2阅读系统）做渲染。   
    >在这个版本，HTML5的track元素是个例外，不受核心媒体类型规则的限制：外来资源可以不提供核心媒体类型备选，直接通过track引用。  

EPUB样式表的内在备选   
    >使用@font-face机制嵌入内容文件或EPUB样式表的字体可能是国外资源。阅读系统在为不受支持的字体确定备选的时候，必须使用[字体样式匹配规则]( http://www.w3.org/TR/css3-fonts/#font-style-matching )（[CSS3Fonts]）。  

没有内在备选时的manifest备选  

可以在没办法提供内在备选的上下文里引用外部资源（）。也就是直接从spine的itemref元素，从（HTML5）[XHTML 内容文件]( http://www.idpf.org/epub/301/spec/epub-publications.html#gloss-content-document-epub-xhtml)的img、iframe和link元素，以及从EPUB样式表的@import规则。  

### Manifest备选  

Manifest的item代表出版物资源，在它上面使用fallback属性可以提供manifest的fallback属性（或：备选的提供用的是manifest里item元素的fallback属性，item元素代表出版物资源）。fallback属性的IDREF （[XML](http://idpf.org/epub/301/spec/epub-publications.html#refXML)）值应该落实到manifest里的另一个item。这个备选item自身可能指定另一个备选项目，以此类推。  

从某个给定item的fallback属性开始的全部ID引用，它们按顺序排列的清单就是那个item的fallback链。备选链里面资源的顺序就是作者希望的备选顺序。  

阅读系统，如果不支持给定出版物资源的媒体类型，就应该通读fallback链，直到找到至少一个支持的资源，可以代替不受支持的资源。如果阅读系统支持fallback链里面的多个出版物资源，它可以根据那个资源的具体属性来选择，否则就应该执行作者希望的fallback顺序。  

备选链必须下面的要求之一：  
	 对于直接引自书脊itemref元素的外部资源，链内不得少于一个EPUB内容文件；
	 对于没法提供内部备选的外部资源，链内必须至少含有一个核心媒体类型。  

fallback链不得循环，即不得自引用链内的item元素。  

备选也可能提供给属于EPUB内容文件的顶级内容文件。阅读系统可以选择利用这些备选，以便找到一个内容文件的最佳版本，渲染在给定的上下文里面。何时可以利用此功能的一个例子，是为脚本内容[ContentDocs301]( http://idpf.org/epub/301/spec/epub-publications.html#refContentDocs3)提供备选的时候（[fallbacks for scripted content]( http://idpf.org/epub/301/spec/epub-contentdocs.html#confreq-cd-scripted-flbk)）。

## 出版资源位置   

所有出版资源都必须位于EPUB容器，除了以下的例外：

     >音频资源可放在容器里面或远程。
     >视频资源可放在容器里面或远程。
     >引自ariadescribedat属性的描述可以放在容器里，也可以（放在）远端（remotely）。  
[ariadescribedat]( http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-xhtml-aria-describedat)（[ContentDocs301]( http://idpf.org/epub/301/spec/epub-publications.html#refContentDocs3)）
作者应该优先把音频和视频资源放在容器中，以允许用户没有网络也能够访问整个文稿。  

     注：
     不论给定资源是核心媒体类型资源还是外来资源，上面关于出版物位置的规则都适用。  

     注： 
     EPUB出版物加进远程资源，是通过manifest里面item元素的remote-resources属性。

## XML合规条件  

所有基于XML的媒体类型出版物都必须满足下列限制要求：   

*    它必须是符合[Conformance of Documents](http://www.w3.org/TR/REC-xml-names/#Conformance )（[XMLNS]( http://idpf.org/epub/301/spec/epub-publications.html#refXMLNamespaces)）规定的XML1.0文件；
*    外部识别符[External identifiers]( http://www.w3.org/TR/2008/PER-xml-20080205/#NT-ExternalID)不得出现在文件类型声明里面[XML]( http://idpf.org/epub/301/spec/epub-publications.html#refXML)；
*    不得使用XInclude（[XInclude]( http://idpf.org/epub/301/spec/epub-publications.html#refXInclude)）；
*    必须按照UTF-8或UTF-16（[Unicode]( http://idpf.org/epub/301/spec/epub-publications.html#refUnicode5)）编码。  

不论所给的出版物资源是核心媒体类型资源，还是外来资源，都必须应用上面的限制。  

# A.  Package Document Schema 包文件架构（schema）  

包文件的架构可以在 http://www.idpf.org/epub/301/schema/package-30.nvdl 得到。  

使用该架构来进行验证，处理器需要支持[[NVDL]( http://idpf.org/epub/301/spec/epub-publications.html#refNVDL)、[RelaxNG]( http://idpf.org/epub/301/spec/epub-publications.html#refRelaxNG)、[ISOSchematron]( http://idpf.org/epub/301/spec/epub-publications.html#refISOSchematron)和[XSD-DATATYPES]( http://www.idpf.org/epub/301/spec/epub-publications.html#refXSDDatatypes)。  

    注：
    NVDL的架构层也可以用一个多关验证来代替，即使用嵌入的RELAX NG和单独的ISO Schematron schemas。  

# B. application/oebps-package+xml 媒体类型  

本附录是说明性质的。  

本附录为EPUB包文件注册application/oebps-package+xml媒体类型。包注册取代[FC4839]( http://idpf.org/epub/301/spec/epub-publications.html#refRFC4839)。  

包文件是对EPUB出版物（[Publications301](http://www.idpf.org/epub/301/spec/epub-publications.html#refPublications3)）的rendition进行描述的XML文件，它指定出版物里面的资源，也提供元数据信息。包文件及其相关标准由IDPF维护和定义。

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
    本媒体类型注册是用于EPUB包文件，说明见[Publications 3.0 specification]( http://www.idpf.org/epub/301/spec/epub-publications.html EPUB)（EPUB出版物3.0标准）。 
    EPUB出版物3.0规范取代[Open Packaging Format 2.0.1规范]( http://idpf.org/epub/20/spec/OPF_2.0.1_draft.htm)，它也使用application/oepbs-package+xml媒体类型。 
 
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

