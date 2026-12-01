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


% 数据协方差矩阵
SNRin_dB = 30; % 信噪比 30 dB
Pn = 1; % 噪声功率 0 dB
Ps = Pn * 10^(SNRin_dB/10); % 信号功率
Rx = responseVector * responseVector' * Ps + Pn * eye(M);


% MVDR 加权向量
theta_observe = [-10 10];
w1 = MVDR(theta_observe(1),theta,manifoldMat,Rx);
w2 = MVDR(theta_observe(2),theta,manifoldMat,Rx);
```

# 波束图
```matlab
B1 = w1' * manifoldMat;
B2 = w2' * manifoldMat;
figure(1);
plot(theta,db(abs(B1)),theta,db(abs(B2)),'-.');
legend('$\theta_\mathrm{o}=-10^\circ$', ...
       '$\theta_\mathrm{o}=10^\circ$',  ...
       'Interpreter','latex', ...
       'Location','best', ...
       'IconColumnWidth',15);
title('(a)波束图');
xlabel('$\theta / (^\circ)$','Interpreter','latex');
ylabel('$20\lg|B(\theta)| / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-100 5]);
xticks([-90 -60 -30 0 30 60 90]);
```

![figure_0.png](./Example2_3_media/figure_0.png)

# 方位谱
```matlab
P = zeros(1,length(theta));


for i = 1:length(theta)
    w = MVDR(theta(i),theta,manifoldMat,Rx);
    P(i) = w' * Rx * w;
end


figure(2);
plot(theta0,SNRin_dB,'o',theta,pow2db(abs(P)));
title('(b)方位谱');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg|P(\theta_\mathrm{o})| / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-15 40]);
xticks([-90 -60 -30 0 30 60 90]);
legend('真实信号','方位谱');
```

![figure_1.png](./Example2_3_media/figure_1.png)

# 加权向量范数
```matlab
w_norm = zeros(1,length(theta));


for i = 1:length(theta)
    w = MVDR(theta(i),theta,manifoldMat,Rx);
    w_norm(i) = norm(w);
end


figure(3);
plot(theta,db(w_norm));
title('(c)加权向量范数');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg {\Vert \mathbf{w} (\theta_\mathrm{o}) \Vert} ^2 / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-15 30]);
xticks([-90 -60 -30 0 30 60 90]);
```

![figure_2.png](./Example2_3_media/figure_2.png)

```matlab
% MVDR 加权向量
function w = MVDR(theta_observe,theta,manifoldMat,Rx) 
    steeringVector = manifoldMat(:,theta==theta_observe);
    fenzi = Rx \ steeringVector;
    fenmu = steeringVector' * fenzi;
    w = fenzi / fenmu;
end
```