# 1.前言
  中文分词是自然语言处理基本技术， 一种简单的分词方法是基于词典的分词方法。本文介绍一种基于三叉Trie树（三叉搜索树）的中文分词方法。算法首先针对词典构造一棵三叉搜索树， 其次利用正向最大匹配原理，通过查找三叉搜索树对中文文本进行切分。
# 2.三叉搜索树
## 2.1 三叉搜索概念
  三叉搜索树为标准Trie树（前缀树）和二叉搜索树的混合体， 它有和标准Trie树差不多的查找速度，但是和二叉搜索一样只需要相对较小的内存空间。如下图所示，
![](http://img.blog.csdn.net/20131231101200328?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvc2hlbl9nYW5n/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
上图为有序词典（as  at  be  by  he  in  is it  of  on  or  to），经过平衡化处理后构造出来的三叉搜索树，具体构造方法见下节"三叉搜索树构造"
## 2.3 三叉搜索树构造
# 3.中文切词