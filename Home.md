Welcome to the ZCColorPicker wiki!

![截屏2022-08-29 14 11 51](https://user-images.githubusercontent.com/95558548/187134582-64aa8ce0-ee7f-4696-a3e0-b92356e2dd5c.png)

色盘选择器，可以设置初始颜色，随意拖动选色器选择任意颜色。

```oc
    WEAKSELF(self)
    self.picker = [[ZCColorPicker alloc] initWithFrame:CGRectMake((DEVICE_WIDTH - 210)/2, 120, 210, 210) bubble:20];
    self.picker.complention = ^(UIColor *color, BOOL update) {
        weakSelf.view.backgroundColor = color;
    };
    [self.view addSubview:self.picker];

    ///初始颜色
    [self.picker changeColor:[UIColor greenColor]];
```