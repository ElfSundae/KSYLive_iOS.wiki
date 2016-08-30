## 1. 问题描述
  正确集成金山SDK到自己的项目中，能过成功实现预览和推流功能，在切换到后台（点击home、锁屏等），再切回来的时候，会偶现crash。
## 2. 改善方法（以kit类为例）
  ```
1.手动注册通知：
    NSNotificationCenter *notiftication = [NSNotificationCenter defaultCenter];
  ```
  ```
2.添加对APP将要暂停运行事件的响应：
    [notiftication addObserver:self
                      selector:@selector(willResignned:)
                          name:UIApplicationWillResignActiveNotification
                        object:nil];
  ```
  ```
3.添加对APP重新开始运行事件的响应：
    [notiftication addObserver:self
                      selector:@selector(becameActive:)
                          name:UIApplicationDidBecomeActiveNotification
                        object:nil];
  ```
  ```
4.APP将要暂停运行：
    - (void)willResignned:(NSNotification *)not{
        [_kit.capDev removeAllTargets];
    }
  ```
  ```
5.APP重新开始运行
    - (void)willResignned:(NSNotification *)not{
        [_kit setupFilter:self.ksyFilterView.curFilter];
    }
  ```
  ```
6.移除通知
    - (void)viewDidDisappear:(BOOL)animated{
       [[NSNotificationCenter defaultCenter] removeObserver:self];
    }
  ```
   