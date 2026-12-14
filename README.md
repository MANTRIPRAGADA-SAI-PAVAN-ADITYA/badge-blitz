# badge-blitz

A tiny Python toolkit for everyday developer tasks.

## Tools included

| Script | What it does |
|--------|-------------|
| `timer.py` | Countdown timer with sound alert |
| `colors.py` | Convert between HEX, RGB, and HSL |
| `slugify.py` | Turn any string into a URL-safe slug |

## Usage

```bash
python timer.py 25        # 25-minute pomodoro timer
python colors.py "#ff6b6b" # convert HEX → RGB → HSL
python slugify.py "Hello World!" # → hello-world
```

## Requirements

Python 3.8+, no external dependencies.





WITH source_roles AS (
    -- Property relationships
    SELECT
        'PROPERTY' AS source_type,
        p.edp_property_building_skey AS source_entity_id,
        f.dim_organization_skey,
        f.dim_party_organization_role_skey AS dim_party_role_skey,
        f.dim_property_organization_role_contact_skey AS dim_contact_skey
    FROM UAT_APAC_EDPDM_DB.DATA.fact_property_role f
    JOIN UAT_APAC_EDPDM_DB.DATA.dim_property_building p
        ON p.dim_property_building_skey = f.dim_property_building_skey
    WHERE f.transaction_f IS DISTINCT FROM 'D'
      AND p.transaction_f IS DISTINCT FROM 'D'
      AND EXISTS (
          SELECT 1
          FROM UAT_PACIFICDM_DB.ATLAS.VW_MIQ_UAT_PROPERTY v
          WHERE v.property_id = p.edp_property_building_skey
      )

    UNION ALL

    -- Lease relationships
    SELECT
        'LEASE',
        l.edp_lease_arrangement_skey,
        f.dim_organization_skey,
        f.dim_party_role_skey,
        f.dim_property_organization_role_contact_skey
    FROM UAT_APAC_EDPDM_DB.DATA.fact_availability_arrangement_party_role f
    JOIN UAT_APAC_EDPDM_DB.DATA.dim_property_lease l
        ON l.dim_property_lease_skey = f.dim_property_lease_skey
    WHERE f.transaction_f IS DISTINCT FROM 'D'
      AND l.transaction_f IS DISTINCT FROM 'D'
      AND EXISTS (
          SELECT 1
          FROM UAT_PACIFICDM_DB.ATLAS.VW_MIQ_UAT_LEASE v
          WHERE v.comp_id = l.edp_lease_arrangement_skey
      )

    UNION ALL

    -- Availability relationships
    SELECT
        'AVAILABILITY',
        a.edp_property_space_availability_skey,
        f.dim_organization_skey,
        f.dim_party_role_skey,
        f.dim_property_organization_role_contact_skey
    FROM UAT_APAC_EDPDM_DB.DATA.fact_availability_arrangement_party_role f
    JOIN UAT_APAC_EDPDM_DB.DATA.dim_property_space_availability a
        ON a.dim_property_space_availability_skey =
           f.dim_property_space_availability_skey
    WHERE f.transaction_f <> 'D'
      AND a.transaction_f <> 'D'
      AND EXISTS (
          SELECT 1
          FROM UAT_PACIFICDM_DB.ATLAS.VW_MIQ_UAT_AVAILABILITY v
          WHERE v.property_space_availability_skey =
                f.dim_property_space_availability_skey
      )
)
SELECT DISTINCT
    s.source_type,
    s.source_entity_id,
    o.edp_party_organization_skey AS source_company_id,
    r.party_role_type_skey AS source_role_id,
    r.party_role_type_desc AS role_name,
    c.edp_party_individual_skey AS source_contact_id
FROM source_roles s
JOIN UAT_APAC_EDPDM_DB.DATA.dim_organization o
    ON o.dim_organization_skey = s.dim_organization_skey
JOIN UAT_APAC_EDPDM_DB.DATA.dim_party_role r
    ON r.dim_party_role_skey = s.dim_party_role_skey
JOIN UAT_APAC_EDPDM_DB.DATA.dim_individual c
    ON c.dim_individual_skey = s.dim_contact_skey
WHERE (
        s.source_type = 'AVAILABILITY'
        AND o.transaction_f <> 'D'
        AND c.transaction_f <> 'D'
        AND r.party_role_type_desc IN ('Listing Representative', 'Lessor')
      )
   OR (
        s.source_type IN ('PROPERTY', 'LEASE')
        AND o.transaction_f IS DISTINCT FROM 'D'
        AND c.transaction_f IS DISTINCT FROM 'D'
        AND r.transaction_f IS DISTINCT FROM 'D'
      );
