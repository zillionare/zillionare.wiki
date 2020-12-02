近期pip做了升级,请见 [pip升级announcement](https://discuss.python.org/t/announcement-pip-20-2-release/4863)

ERROR: After October 2020 you may experience errors when installing or updating package
s. This is because pip will change the way that it resolves dependency conflicts. 

We recommend you use --use-feature=2020-resolver to test your packages with the new res
olver before it becomes the default.

可能由于这个升级的原因，会导致在安装omega/omicron时，出现反复多次解析某些包的问题。我们猜测是pip升级导致的问题（即使您仍然在使用旧版的pip，也可能因为pip后台升级导致此问题）。

建议您等待一两天左右再安装Omega/Omicron。同时，我们也在准备升级为Poetry，以便更好地解决dependency resolution问题。