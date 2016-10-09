Welcome to the computational-advertising wiki!

### Ranking Relevance in Yahoo Search
KDD2016 applied data science track的best paper 是yahoo的"[Ranking Relevance in Yahoo Search](http://www.kdd.org/kdd2016/papers/files/adf0361-yinA.pdf)"。search relevance的各个部分基本都涉及了(query rewriting/ranker/ranking strategy/semantic matching feature), 除了基本GBDT model这些，其中用query-click-url的二分图做了一个simrank propagation model (用click作为建边作为weight,连接query 和 url，双向propagate，类似page rank，多个iteration直到converge)，用这个click similarity做为feature再扔进model，这是他们model 里面最重要的一个feature。