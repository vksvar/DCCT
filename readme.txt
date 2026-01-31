%% training setup %%

options = trainingOptions('adam', ...
    'InitialLearnRate',2e-4, ...
    'MaxEpochs',60, ...
    'MiniBatchSize',4, ...
    'Shuffle','every-epoch', ...
    'Plots','training-progress');

net = trainNetwork(hazyImgs, clearImgs, dcctNet(), options);
I = im2single(imread('hazy.jpg'));

lgraph = dcctNet();
net = dlnetwork(lgraph);

% load('dcct_weights.mat','net')

J = dcctDehaze(net, I);

imshowpair(I, J, 'montage')
title('Hazy vs DCCT Dehazed')

%% Loss %%
L = MSE(J_pred, J_gt);
