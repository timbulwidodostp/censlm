# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Censored Linear Models Use clm (censlm) With (In) R Software
install.packages("remotes")
remotes::install_github("mikmart/censlm")
library("censlm")
censlm = read.csv("https://raw.githubusercontent.com/timbulwidodostp/censlm/main/censlm/censlm.csv",sep = ";")
# Estimation Censored Linear Models Use clm (censlm) With (In) R Software
crp <- censlm$crp
lloq <- censlm$lloq
obs <- censlm$obs
censlm <- clm(log(obs) ~ 1, left = log(lloq))
summary(censlm)
# Censored Linear Models Use clm (censlm) With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished