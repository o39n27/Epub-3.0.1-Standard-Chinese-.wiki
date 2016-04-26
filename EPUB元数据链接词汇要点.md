原文见：[EPUB Metdata Link Vocabulary](http://www.idpf.org/epub/vocab/package/link/)

## 摘要（中文翻译未更新）


用作metadata的[link]( http://www.idpf.org/epub/301/spec/epub-publications.html#sec-link-elem)元素[rel]( http://www.idpf.org/epub/301/spec/epub-publications.html#attrdef-link-rel)属性的各个属性，定义在[Link Relationships Vocabulary]( http://www.idpf.org/epub/vocab/package/link/)规范里。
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

