`<Dropzone
        multiple={false}
        maxFiles={1}
        getUploadParams={getUploadParams}
        onChangeStatus={handleChangeStatus}
        accept="image/*,audio/*,video/*"
        inputContent={(files, extra) => (extra.reject ? 'png, gif, jpg, jpeg files only, 200Kb max' : 'Drag Files')}
        styles={{
          dropzoneReject: { borderColor: 'red', backgroundColor: '#DAA' },
          inputLabel: (files, extra) => (extra.reject ? { color: 'red' } : {}),
        }}
      />`