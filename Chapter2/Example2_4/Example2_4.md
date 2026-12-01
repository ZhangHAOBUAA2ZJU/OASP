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
manifoldMat = exp(-1j*2*pi*f0*tau);


% 真实信号的方向响应向量
theta0 = [-10 10];
responseVectors = [manifoldMat(:,theta==theta0(1)) ...
                   manifoldMat(:,theta==theta0(2))];


% 数据协方差矩阵
SNRin_dB = [15 30];
Pn = 1;
Ps = Pn * 10.^(SNRin_dB/10);
Rx = responseVectors * diag(Ps) * responseVectors' ...
     + Pn * eye(M);
```

# 常规波束形成
```matlab
P_cbf = zeros(1,length(theta));


for i = 1:length(theta)
    w_cbf = manifoldMat(:,i) / M;
    P_cbf(i) = w_cbf' * Rx * w_cbf;
end


figure(1);
plot(theta0,SNRin_dB,'o',theta,pow2db(abs(P_cbf)));
title('(a)常规波束形成');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg|P(\theta_\mathrm{o})| / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-15 40]);
xticks([-90 -60 -30 0 30 60 90]);
legend('真实信号','方位谱');
```

![figure_0.png](./Example2_4_media/figure_0.png)

# MVDR 波束形成
```matlab
P_mvdr = zeros(1,length(theta));


for i = 1:length(theta)
    w_mvdr = MVDR(theta(i),theta,manifoldMat,Rx);
    P_mvdr(i) = w_mvdr' * Rx * w_mvdr;
end


figure(1);
plot(theta0,SNRin_dB,'o',theta,pow2db(abs(P_mvdr)));
title('(b)MVDR 波束形成');
xlabel('$\theta_\mathrm{o} / (^\circ)$','Interpreter','latex');
ylabel('$10\lg|P(\theta_\mathrm{o})| / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-15 40]);
xticks([-90 -60 -30 0 30 60 90]);
legend('真实信号','方位谱');
```

![figure_1.png](./Example2_4_media/figure_1.png)

```matlab
% MVDR 加权向量
function w = MVDR(theta_observe,theta,manifoldMat,Rx) 
    steeringVector = manifoldMat(:,theta==theta_observe);
    fenzi = Rx \ steeringVector;
    fenmu = steeringVector' * fenzi;
    w = fenzi / fenmu;
end
```