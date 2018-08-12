Welcome to the vue-demo wiki!
https://blog.csdn.net/yihanzhi/article/details/74200618  

  
技巧：https://juejin.im/post/5adc99f56fb9a07abd0d3ee7#heading-3  
  
  
  
重点是非父子组件通信 https://blog.csdn.net/mr_fzz/article/details/54636833
  
mixin：扩展组件的一种办法，将需要重复用到的属性和方法进行提取  
  
单纯组件引用：  
          父组件 + 子组件 >>> 父组件 + 子组件  
     mixins：  
          父组件 + 子组件 >>> new父组件  
   
值得注意的是，在使用mixins时，父组件和子组件同时拥有着子组件内的各种属性方法，但这并不意味着他们同时共享、同时处理这些变量，两者之间除了合并，是不会进行任何通信的  