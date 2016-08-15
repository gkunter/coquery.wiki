    def get_visible_columns(df):
        return [x for x in df.columns if not x.startswith("coquery_invisible")]

    df = pd.DataFrame({'Pos2': {0: 'NN', 1: 'JJ', 2: 'VV', 3: 'NN', 4: 'JJ', 5: 'VV', 6: 'NN', 7: 'JJ', 8: 'VV', 9: 'NN', 10: 'JJ', 11: 'VV'}, 'Pos1': {0: 'NN', 1: 'NN', 2: 'NN', 3: 'NN', 4: 'NN', 5: 'NN', 6: 'JJ', 7: 'JJ', 8: 'JJ', 9: 'JJ', 10: 'JJ', 11: 'JJ'}, 'Gender': {0: 'm', 1: 'f', 2: 'm', 3: 'f', 4: 'm', 5: 'f', 6: 'm', 7: 'f', 8: 'm', 9: 'f', 10: 'm', 11: 'f'}, 'Freq': {0: 12, 1: 11, 2: 87, 3: 6, 4: 85, 5: 69, 6: 20, 7: 92, 8: 8, 9: 7, 10: 39, 11: 42}, 'coquery_invisible_corpus_id': {0: 7235, 1: 2228, 2: 8911, 3: 9427, 4: 6680, 5: 3868, 6: 5486, 7: 9186, 8: 7643, 9: 5559, 10: 1303, 11: 2878}, 'Prop': {0: 0.025104602510460251, 1: 0.023012552301255231, 2: 0.18200836820083682, 3: 0.012552301255230125, 4: 0.17782426778242677, 5: 0.14435146443514643, 6: 0.041841004184100417, 7: 0.19246861924686193, 8: 0.016736401673640166, 9: 0.014644351464435146, 10: 0.081589958158995821, 11: 0.087866108786610872}})

    vis_col = get_visible_columns(df)

    cat_col = list(df[vis_col].select_dtypes(include=[object]).columns.values)
    num_col = list(df[vis_col].select_dtypes(include=[np.number]).columns.values) + ["coquery_invisible_corpus_id"]

    agg_fnc = {}
    for col in num_col:
        if col.startswith(("Freq", "Prop")):
            agg_fnc[col] = sum
        elif col.startswith("coquery_invisible"):
            agg_fnc[col] = lambda x: int(x.iloc[0])
        else:
            agg_fnc[col] = np.mean


    piv = df.pivot_table(index=cat_col[:-1], columns=[cat_col[-1]], values=num_col, margins=True, aggfunc=sum).reset_index()

    l1 = pd.Series(piv.columns.levels[-2][piv.columns.labels[-2]])
    l2 = pd.Series(piv.columns.levels[-1][piv.columns.labels[-1]]) 

    def _get_column_label(row):
        if row[1] == "All":
            if agg_fnc[row[0]] == sum:
                s = "TOTAL({})"
            elif agg_fnc[row[0]] == np.mean:
                s = "MEAN({})"
            else:
                s = "{}({}=ANY)"
            return s.format(row[0], row.index[1])
        elif row[1]:
            print(agg_fnc[row[0]])
            return "{}({}='{}')".format(row[0], row.index[1], row[1].replace("'", "''"))
        else:
            return row[0]
        

    piv.columns = pd.concat([l1, l2], axis=1).apply(_get_column_label, axis="columns")
