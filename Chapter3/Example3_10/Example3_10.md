```matlab
clc; clear; close all


phi = linspace(0, 2*pi, 361);
d_lambda = [0.05, 0.25, 0.5].';


B = 1/2 - 1/2*exp(1j*2*pi*d_lambda*(cos(phi)-1));
B_abs = abs(B);
figure
polarplot(phi, B_abs(1,:), phi, B_abs(2,:), phi, B_abs(3,:));
legend('$d = 0.05\lambda$','$d = 0.25\lambda$','$d = 0.5\lambda$', 'Interpreter','latex');
rlim([0 1.2]);
rticks([0.5 1]);
thetaticklabels({'$0$','$30$','$60$','$90$','$120$','$150$', ...
    '$180$','$-150$','$-120$','$-90$','$-60$','$-30$'});
pax = gca;
pax.TickLabelInterpreter = 'latex';
pax.ThetaZeroLocation = "top";
pax.ThetaDir = "clockwise";
```

![figure_0.png](./Example3_10_media/figure_0.png)