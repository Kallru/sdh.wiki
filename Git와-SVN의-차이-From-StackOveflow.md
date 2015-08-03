출처:http://stackoverflow.com/questions/871/why-is-git-better-than-subversion
모두의 힘을 모아 틈틈히 번역해보자

# Why is Git better than Subversion?
(왜 깃이 서브버전보다 나은가?)

Git is not better than Subversion. But is also not worse. It's different.  
(깃이 서브보다 좋은게 아니다, 하지만 나쁘지도 않다. 두개가 다를뿐!)  
깃이 서브버전보다 좋은건 아니다 그렇다고 나쁘지도 않다. 두개는 서로 다르다

The key difference is that it is decentralized.  
( 개가 다른건 분산되어 있다는 것이다)  
( 키차이는 개가 분산되어 있다.  
(의역: 두개가 다른 핵심은 그것이 분산적이다.)  
( 가장 큰 차이점은 분산화에 있다. )  
핵심 차이는 분산화이다

Imagine you are a developer on the road, you develop on your laptop and you want to have source control so that you can go back 3 hours.  
(상상해보자 지금 너는 길 바닥에 있는 개발자고, 랩탑으로 개발하고 있다. 너는 소스컨트롤로 3시간 전으로 돌아가고 싶다. )  
(좀더 의역: 예를 들어, 밖에서 랩탑을 이용해서 개발 하던 중, 3시간 전 소스로 돌아가고 싶다고 가정하면 )  
상상해보자 너는 길에서 너의 랩탑으로 개발하고 있다 그리고 소스 컨트롤을 갖고 싶다, 그것은 넌 3시간 전으로 돌아갈수 있다.


With Subversion, you have a Problem: The SVN Repository may be in a location you can't reach (in your company, and you don't have internet at the moment), you cannot commit. If you want to make a copy of your code, you have to literally copy/paste it.  
(SVN의 경우엔, 넌 문제를 갖게 된다. SVN 레포지토리에 아마도 접근하지 못할꺼다(회사 안에서도 인터넷을 전혀 쓸수 없다면), 너는 커밋 할수 없다. 너가 니 코드를 복사 하고 싶다면 너는 말 그대로 카피/페이스트 뿐이다)

SVN은 문제가 있다. SVN 리포지토리는 아마도 니 범위 안에 없다, (회사 안에서, 그때 인터넷을 사용 할 수 없다면), 너는 커밋 할 수 없다. 만약 너가 너의 코드를 복사 하고 싶다면, 너는 그야말로 카피/페이스트 이다.

SVN의 경우, 너는 문제를 갖게 된다. SVN 리포지토리는 너가 도달 할 수 없는 위치에 있을 것이다.(회사 안에서 인터넷을 사용 할수 없는 순간에도) 당신은 커밋 할 수 없다. 니가 너의 코드를 복사 하고 싶다면 넌 문자 그대로 카피앤페이스트를 해야한다.

With Git, you do not have this problem. Your local copy is a repository, and you can commit to it and get all benefits of source control. When you regain connectivity to the main repository, you can commit against it. 
Git의 경우, 넌 아무 문제가 없다. 너의 로컬 복사는 하나의 리포지토리이다, 그리고 그것에 커밋 할 수 있다 그리고 모든 소스 컨트롤의 혜택을 갖는다. 니가 메인 리포지토리에 연결을 회복 했을 때, 넌 거기에 대해서 커밋 할 수 있다.

This looks good at first, but just keep in mind the added complexity to this approach.  
처음에 주목해라?, 하지만 이 방법에는 추가된 복잡성을 염두해 두어야 한다.  

Git seems to be the "new, shiny, cool" thing. It's by no means bad (there is a reason Linus wrote it for the Linux Kernel development after all), but I feel that many people jump on the "Distributed Source Control" train just because it's new and is written by Linus Torvalds, without actually knowing why/if it's better.  
깃은 새롭고, 빛나고, 쿨해보인다. 그것은 나쁜 의미가 아니다. (그것들의 이유는 리누스가 리눅스 커널 개발을 위해 모든 이후에 작성했다.???)

하지만 나는 많은 사람들이 그냥 따라서 "분산 소스 컨트롤"로 점프 한 것으로 느낀다. 왜냐하면 그것은 새롭고, 리누스 토라벌스에 의해 작성됬고, 실제로 왜 그것이 더 나은지 모르고  

Subversion has Problems, but so does Git, Mercurial, CVS, TFS or whatever.  
서브버전은 문제들을 갖고 있다, 하지만 그래서 깃, 머큐리얼, CVS, TFS 또는 어떤 것이든 해라???

Edit: So this answer is now a year old and still generates many upvotes, so I thought I'll add some more explanations. In the last year since writing this, Git has gained a lot of momentum and support, particularly since sites like GitHub really took off. I'm using both Git and Subversion nowadays and I'd like to share some personal insight.

First of all, Git can be really confusing at first when working decentralized. What is a remote? and How to properly set up the initial repository? are two questions that come up at the beginning, especially compared to SVN's simple "svnadmin create", Git's "git init" can take the parameters --bare and --shared which seems to be the "proper" way to set up a centralized repository. There are reasons for this, but it adds complexity. The documentation of the "checkout" command is very confusing to people changing over - the "proper" way seems to be "git clone", while "git checkout" seems to switch branches.

Git REALLY shines when you are decentralized. I have a server at home and a Laptop on the road, and SVN simply doesn't work well here. With SVN, I can't have local source control if I'm not connected to the repository (Yes, I know about SVK or about ways to copy the repo). With Git, that's the default mode anyway. It's an extra command though (git commit commits locally, whereas git push origin master pushes the master branch to the remote named "origin").

As said above: Git adds complexity. Two modes of creating repositories, checkout vs. clone, commit vs. push... You have to know which commands work locally and which work with "the server" (I'm assuming most people still like a central "master-repository").

Also, the tooling is still insufficient, at least on Windows. Yes, there is a Visual Studio AddIn, but I still use git bash with msysgit.

SVN has the advantage that it's MUCH simpler to learn: There is your repository, all changes to towards it, if you know how to create, commit and checkout and you're ready to go and can pickup stuff like branching, update etc. later on.

Git has the advantage that it's MUCH better suited if some developers are not always connected to the master repository. Also, it's much faster than SVN. And from what I hear, branching and merging support is a lot better (which is to be expected, as these are the core reasons it was written).

This also explains why it gains so much buzz on the Internet, as Git is perfectly suited for Open Source projects: Just Fork it, commit your changes to your own Fork, and then ask the original project maintainer to pull your changes. With Git, this just works. Really, try it on Github, it's magic.

What I also see are Git-SVN Bridges: The central repository is a Subversion repo, but developers locally work with Git and the bridge then pushes their changes to SVN.

But even with this lengthy addition, I still stand by my core message: Git is not better or worse, it's just different. If you have the need for "Offline Source Control" and the willingness to spend some extra time learning it, it's fantastic. But if you have a strictly centralized Source Control and/or are struggling to introduce Source Control in the first place because your co-workers are not interested, then the simplicity and excellent tooling (at least on Windows) of SVN shine.