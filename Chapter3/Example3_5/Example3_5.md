```matlab
clc; clear; close all


aperture = 5;
theta = -90:0.1:90;
M = [5 10 30].';
```

# 期望波束观察方向 $\theta_o =0^{\circ }$ 
```matlab
theta_observe = 0;
% 连续线阵
s1 = sind(theta);             
s2 = sind(theta_observe);   
B_aperture = sinc( aperture * (s1 - s2) );  


% 均匀线阵
fenzi = sin( pi * aperture * ( sind(theta) - sind(theta_observe) ) );
fenmu = M .* sin( pi * aperture ./ M * ( sind(theta) - sind(theta_observe) ) );
B = fenzi ./ fenmu;
B = min(B, 1);


figure(1)
plot(theta,db(abs(B_aperture)),'-.', ...
     theta,db(abs(B(1,:))),':' , ...
     theta,db(abs(B(2,:))),'--', ...
     theta,db(abs(B(3,:))));


legend('$\mathrm{aperture}$', ......
       '$d = \lambda$', ...
       '$d = \lambda / 2$', ...
       '$d = \lambda / 6$', ...
       'Interpreter','latex', ...
       'Location','best',...
       'Orientation','horizontal', ...
       'IconColumnWidth',15);


xlabel('$\theta / (^\circ)$','Interpreter','latex');
ylabel('$20\lg|B(\theta)| / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-60 5]);
xticks([-90 -60 -30 0 30 60 90]);
title('(a)期望波束观察方向 \theta_o = 0^\circ');
```

![figure_0.png](./Example3_5_media/figure_0.png)

# 期望波束观察方向 $\theta_o =90^{\circ }$ 
```matlab
theta_observe = 90;
% 连续线阵
s1 = sind(theta);             
s2 = sind(theta_observe);   
B_aperture = sinc( aperture * (s1 - s2) );  


% 均匀线阵
fenzi = sin( pi * aperture * ( sind(theta) - sind(theta_observe) ) );
fenmu = M .* sin( pi * aperture ./ M * ( sind(theta) - sind(theta_observe) ) );
B = fenzi ./ fenmu;
B = min(B, 1);


figure(2)
plot(theta,db(abs(B_aperture)),'-.', ...
    theta,db(abs(B(1,:))),':' , ...
    theta,db(abs(B(2,:))),'--', ...
    theta,db(abs(B(3,:))));


legend('$\mathrm{aperture}$', ......
    '$d = \lambda$', ...
    '$d = \lambda / 2$', ...
    '$d = \lambda / 6$', ...
    'Interpreter','latex', ...
    'Location','best',...
    'Orientation','horizontal', ...
    'IconColumnWidth',15);


xlabel('$\theta / (^\circ)$','Interpreter','latex');
ylabel('$20\lg|B(\theta)| / \mathrm{dB}$','Interpreter','latex');
xlim([-90 90]);
ylim([-60 5]);
xticks([-90 -60 -30 0 30 60 90]);
title('(b)期望波束观察方向 \theta_o = 90^\circ');
```

![figure_1.png](./Example3_5_media/figure_1.png)