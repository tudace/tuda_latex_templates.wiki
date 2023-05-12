# minted

* How to get the same caption layout as for figure/table captions?

  The reason is that the minted package is using float to create the floating environment. That's not directly compatible to KOMA-Script.
  To avoid that conflict, one can add `newfloat=true` to the minted package options. This will load the newfloat package which implements a KOMA-Script compatible mechanism