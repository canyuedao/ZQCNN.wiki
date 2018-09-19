（1）先清洗数据[How-to-clean-your-dataset](https://github.com/zuoqing1988/ZQCNN-v0.0/wiki/How-to-clean-your-dataset)

（2）创建一个批处理文件比如evaluate-tar-far.bat
用记事本/写字板/Notepad++打开
填入
`set proto_file=model\mobilefacenet-res4-8-16-4-dim128.zqparams`

`set model_file=model\mobilefacenet-res4-8-16-4-dim128-emore.nchwbin`

`set blob_name=fc5`

`x64\Release\SampleFaceDatabaseZQCNN make_compact webface1000X50-112X112 tar-far-database.feats tar-far-database.names %proto_file% %model_file% %blob_name% 2 10`

`x64\Release\SampleFaceDatabaseZQCNN compute_similarity_compact tar-far-score.raw tar-far-flag.raw tar-far-info.txt tar-far-database.feats tar-far-database.names 10`

`x64\Release\SampleFaceDatabaseZQCNN evaluate_tar_far tar-far-score.raw tar-far-flag.raw tar-far-info.txt`

最终tar-far数据会在控制台显示。你也可以在cmd里运行
`call evaluate-tar-far.bat>log.txt`
这样运行过程及最终结果都会写在log.txt里