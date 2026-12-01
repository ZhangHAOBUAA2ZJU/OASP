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


% 真实信号的方向响应向量
theta0 = 10;
responseVector = manifoldMat(:,theta==theta0);
```

# 波束图
```matlab
steeringVector = responseVector; % 真实信号的方向响应向量作为导向矢量
w = steeringVector / M; % 常规波束加权向量
B = w' * manifoldMat;
figure(1);
plot(theta,db(abs(B)));
title('(a)波束图');
xlabel('$\theta / (^\circ)$','Interpreter','latex');
ylabel('$20\lg \vert B(\theta) \vert / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-70 5]);
xticks([-90 -60 -30 0 30 60 90]);
grid on;
```

![figure_0.png](./Example2_2_media/figure_0.png)

# 纯信号时波束扫描方位谱
```matlab
% 数据协方差矩阵
Rx = responseVector * responseVector'; 


% 方位谱
P = zeros(1,length(theta));


for i = 1:length(theta)
    w = manifoldMat(:,i) / M;
    P(i) = w' * Rx * w;
end


figure(2);
plot(theta,pow2db(abs(P)));
title('(b)纯信号时波束扫描方位谱');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg \vert P(\theta_\mathrm{o}) \vert / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-70 5]);
xticks([-90 -60 -30 0 30 60 90]);
grid on;
```

![figure_1.png](./Example2_2_media/figure_1.png)

# $\mathrm{SNR_{in} }=30\mathrm{dB}$ 时波束扫描方位谱
```matlab
% 数据协方差矩阵
SNRin_dB = 30; % 信噪比 30 dB
Pn = 1; % 噪声功率 0 dB
Ps = Pn * 10^(SNRin_dB/10); % 信号功率
Rx = responseVector * responseVector' * Ps + Pn * eye(M);


% 方位谱
P = zeros(1,length(theta));


for i = 1:length(theta)
    w = manifoldMat(:,i) / M;
    P(i) = w' * Rx * w;
end


figure(3);
plot(theta,pow2db(abs(P)));
title('(c)SNR_{in}=30dB时波束扫描方位谱');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg \vert P(\theta_\mathrm{o}) \vert / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-15 35]);
xticks([-90 -60 -30 0 30 60 90]);
grid on;
```

![figure_2.png](./Example2_2_media/figure_2.png)

# 不同方向波束阵增益
```matlab
fenzi = abs( manifoldMat' * responseVector ) .^ 2;
fenmu = diag( manifoldMat' * manifoldMat );
G = fenzi ./ fenmu;


figure(4);
plot(theta,pow2db(G));
title('(d)不同方向波束阵增益');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg G_\mathrm{c}(\theta_\mathrm{o}) / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-60 15]);
xticks([-90 -60 -30 0 30 60 90]);
grid on;
```

![figure_3.png](./Example2_2_media/figure_3.png)