```matlab
clc; clear; close all


M = 2;
phi = (0:3600)/10;
d_lambda_list = [0.05, 0.25, 0.5];
phi_observe_list = [90, 0];


for obs_idx = 1:length(phi_observe_list)
    phi_observe = phi_observe_list(obs_idx);
    figure(obs_idx);
    ax = polaraxes;
    ax.ThetaZeroLocation = "top";
    ax.ThetaDir = "clockwise";
    rlim([0 1.2]);
    rticks([0.5 1]);
    thetaticklabels([0 30 60 90 120 150 180 -150 -120 -90 -60 -30]);
    hold(ax, 'on');


    for d_idx = 1:length(d_lambda_list)
        d_lambda = d_lambda_list(d_idx);
        ManifoldMat = exp(1j * 2 * pi * (0:M-1).' * d_lambda * cosd(phi));
        w = ManifoldMat(:, phi == phi_observe) / M;
        B = w' * ManifoldMat;
        polarplot(ax, deg2rad(phi), abs(B), 'DisplayName', sprintf('$d = %s \\lambda$', num2str(d_lambda)));
    end


    hold(ax, 'off');
    title(ax, sprintf('$\\phi_\\mathrm{o} = %d ^\\circ$', phi_observe), 'Interpreter','latex');
    legend(ax, 'Interpreter','latex');
end
```

![figure_0.png](./Example3_8_media/figure_0.png)

![figure_1.png](./Example3_8_media/figure_1.png)