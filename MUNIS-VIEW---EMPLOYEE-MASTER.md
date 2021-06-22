
let
    Source = Sql.Database("yvwlnmun18ci04.tylertech.com", "mu2706"),
    dbo_pr_employee_master = Source{[Schema="dbo",Item="pr_employee_master"]}[Data],
    #"Filtered Rows" = Table.SelectRows(dbo_pr_employee_master, each ([a_bargain_primary] <> "2100" and [a_bargain_primary] <> "2200" and [a_bargain_primary] <> "4000" and [a_bargain_primary] <> "6000" and [a_bargain_primary] <> "7000"))
in
    #"Filtered Rows"