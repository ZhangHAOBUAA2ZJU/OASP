```matlab
clc; clear; close all


% 阵列参数
lambda = 1;
M = 10;
d = lambda / 2;
c = 1500;
f0 = c / lambda;


% 阵列流形矩阵
theta = (-900:900) / 10;
tau = -(0:M-1).' * d * sind(theta) / c;
manifoldMat = exp(-1j*2*pi*f0*tau); % 每一列即为一个角度下的方向响应向量


% 期望方向的方向响应向量
theta0 = 0;
p0 = manifoldMat(:,theta==theta0);
w = p0 / M; % 固定加权向量
```

# 波束图
```matlab
B = w' * manifoldMat;
plot(theta,db(abs(B)));
title('波束图');
xlabel('$\theta / ^\circ$','Interpreter','latex');
ylabel('$20\lg \vert B(\theta) \vert / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-70 5]);
xticks([-90 -60 -30 0 30 60 90]);
```

![figure_0.png](./Example2_1_media/figure_0.png)