### ShowAndTell Advanced (Visual Attention, finetune with decay)

从 105000 开始 finetune, 学习率接续训练时学习率继续 decay, initlr=1.0, decay=0.6

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-107274.eval/out.eval <==
	{'CIDEr': 0.46570480087142974, 'Bleu_4': 0.2191086674663006, 'Bleu_3': 0.29616017191038224, 'Bleu_2': 0.4091033131243936, 'Bleu_1': 0.5731448849123701, 'ROUGE_L': 0.47638193895162623, 'METEOR': 0.26361739275531887, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-121148.eval/out.eval <==
	{'CIDEr': 1.2347122678027007, 'Bleu_4': 0.43566570813567845, 'Bleu_3': 0.5187694167994402, 'Bleu_2': 0.619918051714172, 'Bleu_1': 0.7376927161882084, 'ROUGE_L': 0.6079666926097379, 'METEOR': 0.3532316317036224, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-141572.eval/out.eval <==
	{'CIDEr': 1.1711131434296636, 'Bleu_4': 0.4349628309039307, 'Bleu_3': 0.5159510137405303, 'Bleu_2': 0.6149290451060778, 'Bleu_1': 0.7334652392516001, 'ROUGE_L': 0.60573232806056854, 'METEOR': 0.3485485391111299, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-162296.eval/out.eval <==
	{'CIDEr': 1.1273836090770739, 'Bleu_4': 0.42273667684427935, 'Bleu_3': 0.5006161495626947, 'Bleu_2': 0.5995809362035343, 'Bleu_1': 0.7211301802546656, 'ROUGE_L': 0.59671780184505752, 'METEOR': 0.34108511541580383, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-180714.eval/out.eval <==
	{'CIDEr': 1.4204206372795392, 'Bleu_4': 0.49208459327421417, 'Bleu_3': 0.5735210507068222, 'Bleu_2': 0.6688107361995176, 'Bleu_1': 0.7776067904720776, 'ROUGE_L': 0.64088902777840517, 'METEOR': 0.3782137474324059, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-201429.eval/out.eval <==
	{'CIDEr': 1.4368370975116047, 'Bleu_4': 0.4902321596480561, 'Bleu_3': 0.5725870556662427, 'Bleu_2': 0.6701020692904334, 'Bleu_1': 0.7819463373767803, 'ROUGE_L': 0.6435661233905533, 'METEOR': 0.3789423394900014, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-222072.eval/out.eval <==
	{'CIDEr': 1.4260741501129741, 'Bleu_4': 0.4930106451897408, 'Bleu_3': 0.5728017121978524, 'Bleu_2': 0.6669276235265615, 'Bleu_1': 0.7755983211421558, 'ROUGE_L': 0.63859438021508597, 'METEOR': 0.37491112877277516, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-240416.eval/out.eval <==
	{'CIDEr': 1.5964980229079728, 'Bleu_4': 0.5271141454124754, 'Bleu_3': 0.6072336066608858, 'Bleu_2': 0.6999556022555864, 'Bleu_1': 0.8044791633055615, 'ROUGE_L': 0.66300392078267434, 'METEOR': 0.39002809947024525, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-260170.eval/out.eval <==
	{'CIDEr': 1.5637078774221858, 'Bleu_4': 0.5205912969093995, 'Bleu_3': 0.6007526366733277, 'Bleu_2': 0.6930707779443948, 'Bleu_1': 0.7974344261158429, 'ROUGE_L': 0.65766675258926921, 'METEOR': 0.3879517491454795, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-280867.eval/out.eval <==
	{'CIDEr': 1.62532870820203, 'Bleu_4': 0.5358844764868619, 'Bleu_3': 0.6155956468475519, 'Bleu_2': 0.7072494985374767, 'Bleu_1': 0.8090264102893706, 'ROUGE_L': 0.66549887495319682, 'METEOR': 0.3947917346346786, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-300310.eval/out.eval <==
	{'CIDEr': 1.6737899724825605, 'Bleu_4': 0.5450147864407877, 'Bleu_3': 0.6241285872988414, 'Bleu_2': 0.7148941267919601, 'Bleu_1': 0.8157276568157203, 'ROUGE_L': 0.67257398266168023, 'METEOR': 0.3975994321571077, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-320957.eval/out.eval <==
	{'CIDEr': 1.6634033213728689, 'Bleu_4': 0.5430040195951911, 'Bleu_3': 0.6218563433050309, 'Bleu_2': 0.7126172114999435, 'Bleu_1': 0.8141791033584636, 'ROUGE_L': 0.67203251461781599, 'METEOR': 0.3972044522856004, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-341571.eval/out.eval <==
	{'CIDEr': 1.6984006222198726, 'Bleu_4': 0.5507139703517322, 'Bleu_3': 0.6305184590599363, 'Bleu_2': 0.7219657291238037, 'Bleu_1': 0.8224452785263039, 'ROUGE_L': 0.67651941590088283, 'METEOR': 0.40242281646607353, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-362215.eval/out.eval <==
	{'CIDEr': 1.6960178718280736, 'Bleu_4': 0.5514960797836915, 'Bleu_3': 0.6307094499555583, 'Bleu_2': 0.7210621925765334, 'Bleu_1': 0.8206813061917348, 'ROUGE_L': 0.67508355469967896, 'METEOR': 0.4019735277445542, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-380486.eval/out.eval <==
	{'CIDEr': 1.6835969401254227, 'Bleu_4': 0.546709996303781, 'Bleu_3': 0.6263363522970125, 'Bleu_2': 0.7177266863964339, 'Bleu_1': 0.8195050503576888, 'ROUGE_L': 0.67369221713245286, 'METEOR': 0.4009968140461876, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-400171.eval/out.eval <==
	{'CIDEr': 1.734792310160711, 'Bleu_4': 0.558639248464043, 'Bleu_3': 0.6380814240856519, 'Bleu_2': 0.7286661988044402, 'Bleu_1': 0.8283970687922135, 'ROUGE_L': 0.68239377548856384, 'METEOR': 0.40642273208209834, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-421050.eval/out.eval <==
	{'CIDEr': 1.7257677511369367, 'Bleu_4': 0.5569486716942493, 'Bleu_3': 0.6363206705520824, 'Bleu_2': 0.7267846717702534, 'Bleu_1': 0.8265120533566281, 'ROUGE_L': 0.68056254418392115, 'METEOR': 0.4045773721619342, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-440810.eval/out.eval <==
	{'CIDEr': 1.7115712613065557, 'Bleu_4': 0.5558499996311318, 'Bleu_3': 0.6350407921370217, 'Bleu_2': 0.7252769833277241, 'Bleu_1': 0.8244163133173164, 'ROUGE_L': 0.67842860192656129, 'METEOR': 0.4036840684290523, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-461726.eval/out.eval <==
	{'CIDEr': 1.7589541804846072, 'Bleu_4': 0.5645969428294588, 'Bleu_3': 0.6441742535582696, 'Bleu_2': 0.7339507345438603, 'Bleu_1': 0.8318197976491813, 'ROUGE_L': 0.68475365053475301, 'METEOR': 0.4086901529073242, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-480302.eval/out.eval <==
	{'CIDEr': 1.7455152268298209, 'Bleu_4': 0.5621817660982643, 'Bleu_3': 0.6418279760512436, 'Bleu_2': 0.7322336827732459, 'Bleu_1': 0.8306973982591518, 'ROUGE_L': 0.68268021858709693, 'METEOR': 0.4073197734742577, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-500133.eval/out.eval <==
	{'CIDEr': 1.7447889475624563, 'Bleu_4': 0.5613940162249758, 'Bleu_3': 0.6409039527054217, 'Bleu_2': 0.7311437780323928, 'Bleu_1': 0.830160146286888, 'ROUGE_L': 0.68232338397596415, 'METEOR': 0.40753086129525246, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-520908.eval/out.eval <==
	{'CIDEr': 1.7626077084487164, 'Bleu_4': 0.5639172642397113, 'Bleu_3': 0.6433100919727631, 'Bleu_2': 0.7333345089121394, 'Bleu_1': 0.8318088452403855, 'ROUGE_L': 0.68458705256568975, 'METEOR': 0.40939369772393064, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-541622.eval/out.eval <==
	{'CIDEr': 1.7578124341462538, 'Bleu_4': 0.5638829000273736, 'Bleu_3': 0.6433369582606651, 'Bleu_2': 0.7334721910380856, 'Bleu_1': 0.8317112892143999, 'ROUGE_L': 0.68428301873712416, 'METEOR': 0.40831655140659817, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-560083.eval/out.eval <==
	{'CIDEr': 1.7594315644643419, 'Bleu_4': 0.5633798871547928, 'Bleu_3': 0.6430273296157198, 'Bleu_2': 0.7332498507481183, 'Bleu_1': 0.8317733379412073, 'ROUGE_L': 0.68380315176953055, 'METEOR': 0.4085268744998222, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-580699.eval/out.eval <==
	{'CIDEr': 1.7634097294099458, 'Bleu_4': 0.565194269559459, 'Bleu_3': 0.6449521462970716, 'Bleu_2': 0.7352961393656742, 'Bleu_1': 0.8337732295149322, 'ROUGE_L': 0.68440496305115883, 'METEOR': 0.40881289170614266, 'error': 0}

	==> show_and_tell_advanced_model_attention_finetune_with_decay/model.ckpt-600000.eval/out.eval <==
	{'CIDEr': 1.7528554739608144, 'Bleu_4': 0.5630982296654413, 'Bleu_3': 0.6430270758354999, 'Bleu_2': 0.733393309753308, 'Bleu_1': 0.8319494284687446, 'ROUGE_L': 0.68390081688650439, 'METEOR': 0.40828360436640626, 'error': 0}