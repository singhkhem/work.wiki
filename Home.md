`package com.waysapp.android.data.local.assetdata;`

`import android.content.Context;`

`import com.google.gson.Gson;`
`import com.waysapp.android.data.local.assetdata.model.Country;`
`import com.waysapp.android.data.local.assetdata.model.MasterRecordResult;`
`import com.waysapp.android.data.local.assetdata.model.Result;`
`import com.waysapp.android.data.local.assetdata.model.Table;`
`import com.waysapp.android.data.local.assetdata.model.TripType;`
`import com.waysapp.android.data.local.assetdata.model.VehicleType;`
`import com.waysapp.android.data.remote.model.Bank;`
`import com.waysapp.android.data.remote.model.localpaymentmethods.RazerPayPaymentMethod;`
`import com.waysapp.android.data.remote.model.toll.Toll;`
`import com.waysapp.android.data.remote.model.userdetail.UserDetail;`
`import com.waysapp.android.data.remote.model.waysmenu.Faq.FaqResponse;`
`import com.waysapp.android.utils.CommonUtils;`

`import org.json.JSONException;`
`import org.json.JSONObject;`

`import java.io.IOException;`
`import java.util.ArrayList;`
`import java.util.Iterator;`
`import java.util.List;`

`import javax.inject.Inject;`


`public class AppAssetHelper implements AssetHelper`
`{`

    `private MasterRecordResult masterRecordResult;`

    `private int countryTableIndex = 3;`
    `private int tollTableIndex = 7;`
    `String json = null;`

    `@Inject`
    `public AppAssetHelper(Context context)`
    `{`
        `try`
        `{`
            `json = CommonUtils.loadJSONFromAsset(context, "data/masterrecords.json");`
        `} catch (IOException e)`
        `{`
            `e.printStackTrace();`
        `}`
    `}`

    `@Override`
    `public List<Toll> getAllTollList()`
    `{`
        `//TBD - return toll list`
        `if (masterRecordResult != null)`
        `{`
            `return masterRecordResult.getTables().get(tollTableIndex).getTolls();`
        `} else`
        `{`
            `return null;`
        `}`

    `}`

    `@Override`
    `public List<Country> getCountryList()`
    `{`
        `if (masterRecordResult != null)`
        `{`
            `return masterRecordResult.getTables().get(countryTableIndex).getCountries();`
        `} else`
        `{`
            `return null;`
        `}`
    `}`

    `@Override`
    `public MasterRecordResult getMasterRecordResultFromAsset()`
    `{`
        `return masterRecordResult;`
    `}`

    `@Override`
    `public Result getResult(MasterRecordResult masterRecordResult) {`
        `Result result = null;`
        `if (masterRecordResult != null)`
        `{`
            `result = new Result();`
            `result.setTables(masterRecordResult.getTablesWithTableNameUpdatedDate());`
            `return result;`
        `}`
        `else`
        `{`
            `return result;`
        `}`

    `}`

    `@Override`
    `public void setDataForFirstTimeInSplash() {`

        `if (json != null)`
        `{`
            `masterRecordResult = new Gson().fromJson(json, MasterRecordResult.class);`
        `}`

    `}`

    `@Override`
    `public void setDataMasterRecordForAsset(MasterRecordResult masterRecordForAsset) {`
        `this.masterRecordResult = masterRecordForAsset;`
    `}`

    `@Override`
    `public Country searchCountryCodeByLocale(String local)`
    `{`

        `for (Country country : getCountryList())`
        `{`
            `if (country.getCountryCode().equalsIgnoreCase(local))`
            `{`
                `return country;`
            `}`
        `}`

        `return null;`
    `}`

    `@Override`
    `public List<Table> getTablesList()`
    `{`
        `return masterRecordResult.getTables();`
    `}`

    `@Override`
    `public List<TripType> getTripTypeList()`
    `{`
        `List<TripType>tripTypes=new ArrayList<>();`
        `if (masterRecordResult != null)`
        `{`
            `for(int i=0;i<masterRecordResult.getTables().get(0).getTripType().size();i++)`
            `{`
                `TripType tripType = masterRecordResult.getTables().get(0).getTripType().get(i);`
                `if(tripType.getIsHidden())`
                `{`
                    `tripTypes.add(tripType.getSequenceNo()-1,tripType);`
                `}`
            `}`
            `return tripTypes;`
        `}`
        `return null;`
    `}`

    `@Override`
    `public List<VehicleType> geVehicleTypeList()`
    `{`
        `List<VehicleType>vehicleTypeList = new ArrayList<>();`
        `if (masterRecordResult != null)`
        `{`
            `List<VehicleType>originalList= masterRecordResult.getTables().get(1).getVehicleTypes();`
            `for(int i=0;i<originalList.size();i++)`
            `{`
                `VehicleType vehicleType = originalList.get(i);`
                `vehicleTypeList.add(vehicleType.getSequenceNo()-1,vehicleType);`
            `}`
            `return vehicleTypeList;`
        `}`
        `return null;`
    `}`

    `@Override`
    `public RazerPayPaymentMethod getRazerPayPaymentMethodFromFile(String filePath)`
    `{`
        `return CommonUtils.getJsonFromJson(filePath);`
    `}`

    `@Override`
    `public UserDetail getUserDetailFromAsset(String filePath) {`
        `return CommonUtils.getUserDetailFromJson(filePath);`

    `}`

    `@Override`
    `public FaqResponse getFAQResponse(String filePath) {`
        `return CommonUtils.getFaqResponse(filePath);`
    `}`

    `@Override`
    `public List<Bank> getBanksList(RazerPayPaymentMethod razerPayPaymentMethod)`
    `{`
        `List<Bank> bankList = new ArrayList<>();`
        `String jsonString = new Gson().toJson(razerPayPaymentMethod.getNetbanking());`
        `try`
        `{`
            `JSONObject jsonObject = new JSONObject(jsonString);`
            `Iterator<String> iterator = jsonObject.keys();`
            `while (iterator.hasNext())`
            `{`
                `String key = iterator.next();`
                `Bank bank = new Bank(jsonObject.getString(key), key);`
                `bankList.add(bank);`

            `}`
        `} catch (JSONException e)`
        `{`
            `e.printStackTrace();`
        `}`
        `return bankList;`
    `}`
`}`
