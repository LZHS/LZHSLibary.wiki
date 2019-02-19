# android 防止重复点击

使用方法

```

 ViewClickUtil.Builder
                .setType(ViewClickUtil.Type.VIEW)//设置间隔实现方式 默认RX
                .setTimeUnit(TimeUnit.MILLISECONDS)//设置按钮间隔时间单位 默认毫秒级
                .setSkipDuration(10000)//设置按钮间隔时间 默认800毫秒
                .build()
                .clicks(new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {
                        
                    }
                }, view1, view2, ...);

```