```matlab
clc; clear; close all


% 阵列参数
lambda = 1;
M = 10;
d = lambda / 2;
c = 1500;


theta = -180:0.1:180;
fenzi = sin(pi * M * d *sind(theta) / lambda);
fenmu = M * sin(pi * d *sind(theta) / lambda);
B = fenzi ./ fenmu;
B_abs = abs(B);
B_abs = min(B_abs, 1);


dB = db(B_abs);
dB(dB < -40) = -40;   % 底限截断


polarplot(deg2rad(theta), dB);
rlim([-40, 0])
rticks([-30 -20 -10 0])
thetaticklabels([0 30 60 90 120 150 180 -150 -120 -90 -60 -30]);
ax = gca;
ax.ThetaZeroLocation = "top";
ax.ThetaDir = "clockwise";
title('d = \lambda / 2 时常规波束图');
```

![figure_0.png](./Example3_4_media/figure_0.png)