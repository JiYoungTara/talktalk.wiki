1. applications_app.html 에서 `<netstraw-table-maker t-data="appListTable"></netstraw-table-maker>` 이 부분에서 t-data ="appListTable"

2. applications_app.js 부분에서 settingAppApplication.changeEnabled()  메소드가 실행됨
```
$scope.appInfoTable = {
    division: 'app',
    keyNumberId: 'appKeyNumber',
    details: {},
    copySuccessCallback: function() {
        commonVariable.popupAlert.pushMsgToPopup({
            type: 'normal',
            key: 'good',
            message: '[[.common.word.copy_on]]'
        });
    },
    checkbox: {
        id: 'appCheckbox',
        name: 'Checkbox',
        checked: false,
        click: function() {
            var _this = this;

            var checked;
            if (this.checked) {
                checked = true;
            } else {
                checked = false;
            }

            settingAppApplication.changeEnabled('application', {checked: checked}, function(data) {
                $scope.data.appInfo.enabled = data.application[0].enabled;
                _this.checked = data.application[0].enabled;
                for (var i = 0; i < $scope.appListTable.body.length; i++) {
                    if ($scope.appListTable.body[i].aid === data.application[0].aid) {
                        $scope.appListTable.body[i].enabled = data.application[0].enabled;
                    }
                }
                $scope.$apply();
            });
        }
    }
};
```
3. services/setting/application/application.js  
```
changeEnabled: function(type, checkbox, callback) {
    var _this = this;
    var inputData = getTargetObjForInfoData(this.target, type);
    inputData.enabled = checkbox.checked;

    var key;
    if (type === 'application') {
        key = 'aid';
    } else if (type === 'tier') {
        key = 'tid';
    } else if (type === 'node') {
        key = 'nid';
    }

    this.provider.sendProtocol({
        category: 'admin',
        opcode: type,
        command: 'update',
        data: inputData,
        option: {
            details: getDetailsForChangeEnabled(type),
            return: true
        }
    }, {
        ret: {
            success: function(data) {
                if (callback && typeof callback === 'function') {
                    callback(data);
                }
                if (data[type][0].enabled) {
                    if (_this.commonVariable.popupAlert.pushMsgToPopup && typeof _this.commonVariable.popupAlert.pushMsgToPopup === 'function') {
                        _this.commonVariable.popupAlert.pushMsgToPopup({
                            type: 'normal',
                            key: 'normal',
                            message: getErrorMsgString(type) + '(' + data[type][0][key] + ') 활성화'
                        });
                    }
                } else {
                    if (_this.commonVariable.popupAlert.pushMsgToPopup && typeof _this.commonVariable.popupAlert.pushMsgToPopup === 'function') {
                        _this.commonVariable.popupAlert.pushMsgToPopup({
                            type: 'normal',
                            key: 'normal',
                            message: getErrorMsgString(type) + '(' + data[type][0][key] + ') 비활성화'
                        });
                    }
                }
            },
            error: function(e) {
                if (_this.commonVariable.popupAlert.pushMsgToPopup && typeof _this.commonVariable.popupAlert.pushMsgToPopup === 'function') {
                    _this.commonVariable.popupAlert.pushMsgToPopup({
                        type: 'error',
                        message: getErrorMsgString(type) + ' 활성/비활성화 설정 실패',
                        data: e
                    });
                }
            }
        }
    }, 'POST');
},
```
